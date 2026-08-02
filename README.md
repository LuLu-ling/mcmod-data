# mcmod-data

自动更新 [Plain Craft Launcher 2](https://github.com/PCL-Community/PCL-CE) 的模组数据库文件。

从 [Meloong-Git/PCL](https://github.com/Meloong-Git/PCL) 的 `WikiEntries.txt` 生成 `mcmod.buf`，如有变更则自动发布 release 并提交 PR 到 [PCL-CE](https://github.com/PCL-Community/PCL-CE)。

## GitHub Actions

仓库已经包含 `.github/workflows/update-moddata.yml`。推送到 GitHub 后，在仓库的 **Settings -> Secrets and variables -> Actions** 添加以下 secrets：

| Secret | 说明 |
|---|---|
| `PAT_PCL_CE` | 用于访问 `PCL-Community/PCL-CE` 的 classic PAT，至少需要 `repo` scope；若使用 fine-grained PAT，需要 `Contents: Read and write` 与 `Pull requests: Read and write` |
| `GPG_PRIVATE_KEY` | 用于签名 commit 的 ASCII-armored GPG 私钥（`gpg --export-secret-key --armor <key-id>` 导出）。当前 workflow 使用空 passphrase |

添加后到 **Actions -> Update mcmod.buf from PCL -> Run workflow** 手动运行一次。之后 workflow 会每天北京时间 00:00 自动运行；只有数据发生变化时才会创建 release 并向 PCL-CE 的 `dev` 分支提交 PR。

仓库自身的 `contents: write` 权限已经在 workflow 中声明，不需要额外修改 Actions 的默认权限设置。

## License

[LGPL-3.0 license](https://github.com/PCL-Community/mcmod-data/blob/master/LICENSE)
