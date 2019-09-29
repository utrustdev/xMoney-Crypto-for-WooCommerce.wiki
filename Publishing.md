**Note: This section is only for UTRUST team members or external collaborators with permissions.**

Since we are not yet publishing our plugin directly into WooCommerce marketplace, the publishing needs to be done manually. Therefore, to release a new version of the current code on the `master` branch, you'll need to follow these steps:
1. Update the version on `utrust-for-woocommerce.php` line 7
2. Update `CHANGELOG.md` with all the significant changes since the last version update
3. Open Pull-request, ask for approval and merge to master
4. Download and ZIP the codebase with the name `utrust-for-woocommerce.zip`
5. Go to "Releases" and create a [new Release](https://github.com/utrustdev/plugin-woocommerce/releases/new):
    1. The _tag version_ and _release title_ should be the release version (e.g. `v0.1.2`)
    2. Copy the version changes from the `CHANGELOG.md`
    3. Upload the new `utrust-for-woocommerce.zip` to the attachments
    4. Click `Publish release`
6. Optionally, send a message to the UTRUST Support team to communicate this new release to Merchants using WooCommerce.