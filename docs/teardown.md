# stg を片付ける

stg に作ったものを、課金の止まる順にすべて消す手順です。Terraform で作ったものは `terraform destroy` で消えますが、人が手で作ったもの(GitHub の environment、ドメインの設定、Vault のシークレット)は別に消します。

**この文書の作業はすべて人が行います。Claude Code は実行しません**(CLAUDE.md)。Claude Code は、消す前の確認(`terraform plan -destroy`)と、消えたあとの確認(OCI CLI の読み取り)を行います。

実際の値(OCID・ドメインの URL・SCIM の id など)はこの文書にもコミットにも書きません。`<...>` はプレースホルダです。

## 消すもの

| 何を | 誰が作ったか | どう消すか |
|---|---|---|
| GitHub の environment `stg`(secret 7 つ) | 人(docs/deploy-web-wif.md 2) | 手順 1 |
| Identity Propagation Trust | 人(docs/deploy-web-wif.md 1.3) | 手順 2 |
| 画面用バケットの中身 | `npm run deploy:web` | 手順 3(`npm run clean:web`) |
| stg のリソース 28 個(コンパートメント・VCN・NoSQL・Functions・API Gateway・Vault・鍵・バケットなど) | Terraform | 手順 4・5(`terraform destroy`) |
| OCIR のイメージ | 人(infra/README.md 3)と workflow | 手順 5 で一緒に消えるか確かめる |
| Vault のシークレット | 人(infra/README.md 2) | Vault と一緒に消えるか確かめる(SPEC 13 章の 10) |
| トークン交換用アプリ・グループ・service user | 人(docs/deploy-web-wif.md 1.1・1.2) | 手順 6 |

残すもの: 親コンパートメント(`<project>`)と予算・アラート。予算は最後の請求が確定するまで残します。親コンパートメントと予算は料金がかかりません。

## 手順

### 0. 消す前に確かめる(Claude Code)

```sh
terraform -chdir=infra/envs/stg plan -destroy   # 消える数を確かめる(このリポジトリでは 28)
```

この時点までの料金も控えておきます(請求の画面、または `oci usage-api usage-summary request-summarized-usages`)。

### 1. GitHub の environment `stg` を消す

画面の配置の workflow が動かないようにし、secret も一緒に消します。

```sh
gh api -X DELETE repos/<owner>/<repo>/environments/stg
```

`gh api repos/<owner>/<repo>/environments` に `stg` がなければ消えています。workflow のファイル(`.github/workflows/deploy-web.yml`)は連載の記録として残します。

### 2. Identity Propagation Trust を消す

これで GitHub の JWT を UPST に交換できなくなります。

```sh
oci raw-request --http-method DELETE \
  --target-uri <ドメインの URL>/admin/v1/IdentityPropagationTrusts/<trust の id>
```

応答の `status` が `204 No Content` なら消えています。

### 3. 画面用のバケットを空にする

```sh
npm run clean:web   # バケットは空でないと消せない
```

### 4. Vault の削除日時を入れて apply する

Vault と鍵は、消しても猶予期間(7〜30 日。既定 30 日)が過ぎるまで残ります。最短の 7 日にするため、削除日時を入れてから消します(infra/README.md「削除する」)。

```sh
date -u -v+7d -v+1H +%Y-%m-%dT%H:%M:%SZ   # macOS。今から 7 日と 1 時間後
```

`infra/envs/stg/terraform.tfvars` に入れて apply します。

```hcl
vault_time_of_deletion = "<上で出した日時>"
```

```sh
terraform -chdir=infra/envs/stg apply
```

### 5. terraform destroy

```sh
terraform -chdir=infra/envs/stg destroy
```

- OCIR のリポジトリにイメージが残っていると、リポジトリの削除が失敗するかもしれません(未確認)。失敗したら、イメージを消してからもう一度 destroy します

  ```sh
  oci artifacts container image list --compartment-id <stg コンパートメントの OCID> --all --query 'data.items[].id'
  oci artifacts container image delete --image-id <イメージの OCID>
  ```

- 削除待ちの Vault と鍵があるあいだ、コンパートメントの削除は失敗するかもしれません(SPEC 13 章の 10)。失敗したら、手順 4 の日時が過ぎてからもう一度 destroy します。そのあいだに残る Vault(共有型)と鍵には料金がかかりません

### 6. トークン交換用アプリ・グループ・service user を消す

手順 5 でグループを使うポリシーの文が消えてから行います。

アプリは、無効にしてからでないと消せません。

`app-deactivate.json`:

```json
{
  "schemas": ["urn:ietf:params:scim:schemas:oracle:idcs:AppStatusChanger"],
  "active": false
}
```

```sh
oci raw-request --http-method PUT \
  --target-uri <ドメインの URL>/admin/v1/AppStatusChanger/<アプリの id> \
  --request-body file://app-deactivate.json
oci raw-request --http-method DELETE \
  --target-uri <ドメインの URL>/admin/v1/Apps/<アプリの id>
oci raw-request --http-method DELETE \
  --target-uri <ドメインの URL>/admin/v1/Groups/<グループの id>
oci raw-request --http-method DELETE \
  --target-uri <ドメインの URL>/admin/v1/Users/<service user の id>
```

どれも `204 No Content` なら消えています。

### 7. 消えたことを確かめる(Claude Code)

- `oci search resource structured-search --query-text "query all resources where compartmentId = '<stg コンパートメントの OCID>'"` で、削除待ちの Vault・鍵だけが残っている(またはコンパートメントごと消えている)
- `oci kms management vault get --vault-id <Vault の OCID>` の `lifecycle-state` が `PENDING_DELETION` で、`time-of-deletion` が手順 4 の日時になっている(SPEC 13 章の 9)
- `oci vault secret get --secret-id <シークレットの OCID>` で、シークレットの状態を確かめる(SPEC 13 章の 10)
- ドメインで、trust・アプリ・グループ・service user を `GET` すると `404` になる
- 数日後、請求の画面で NoSQL と API Gateway の料金が増えていないこと
