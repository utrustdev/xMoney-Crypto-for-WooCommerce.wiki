**Note: This section is only for Utrust team members or external collaborators with permissions.**

Since we are not yet publishing our plugin directly into WooCommerce marketplace, the publishing needs to be done manually. Therefore, to release a new version of the current code on the `master` branch, you'll need to follow these steps:
1. Update the version on `utrust-for-woocommerce.php` line 7
2. Update `CHANGELOG.md` with all the significant changes since the last version update
3. Commit the changes, create the tag locally, push changes and push the tag:
```
git commit -am "v1.0.0"
git tag v1.0.0
git push
git push origin v1.0.0
```
This will trigger the GitHub action _create-release_.

4. Go to _Releases_ and edit the new release:
    1. Copy the version changes from the `CHANGELOG.md` to the message body
    2. Click `Publish release`
