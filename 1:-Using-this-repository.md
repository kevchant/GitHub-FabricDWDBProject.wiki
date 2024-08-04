To use this repository you can first import or fork it into GitHub.

There are a number of ways you can do this. For example, you can [fork the repository directly into your own GitHub account](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo?WT.mc_id=DP-MVP-5004032).

Once done, you can can the work with the workflow in the  in the [.github/workflows](https://github.com/kevchant/GitHub-FabricDWDBProject/tree/main/.github/workflows) subfolder.

If you are going to use the contents of the repository for testing then you will need to [create secrets](https://docs.github.com/en/enterprise-cloud@latest/actions/security-guides/using-secrets-in-github-actions?WT.mc_id=DP-MVP-5004032). At the very least you will need the below secrets configured either directly in GitHub or by [reading secrets from Azure Key Vault](https://dev.to/massimobonanni/read-secrets-from-azure-key-vault-in-your-github-action-3d8l)reading secrets from Azure Key Vault:

* SOURCE_DW - Name of the source Data Warehouse.
* FabricDW_Connection_String - Connection string to connect to the target Data Warehouse.




