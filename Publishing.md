**Note: This section is only for UTRUST team members or external collaborators with permissions.**

Since we are not yet publishing our plugin directly into WooCommerce marketplace, the publishing needs to be done manually. Therefore, to release a new version of the current code on the `master` branch, you'll need to follow these steps:
1. Update the version on `utrust-for-woocommerce.php` line 7
2. Update `CHANGELOG.md` with all the significant changes since the last version update
3. Create tag locally `git tag v1.0.0`
4. Push `git push`
5. Push the tag to the remote `git tag origin v1.0.0` (this will trigger the GitHub action `create-release`)
6. Go to _Releases_:
    1. Copy the version changes from the `CHANGELOG.md` to the message body
    2. Click `Publish release`
7. Optionally, send a message to the UTRUST Support team to communicate this new release to Merchants which use WooCommerce.