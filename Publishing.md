**Note: This section is only for Utrust team members or external collaborators with permissions.**

To release a new version of the current code on the `master` branch, you'll need to follow these steps:
1. Update the version on `utrust-for-woocommerce.php` line 7
2. Update `CHANGELOG.md` and `readme.txt` with all the significant changes since the last version update
3. Run (change the release name accordingly):
```
bin/create-release v1.0.0
```
This will trigger the GitHub action _create-release_.

4. Go to [_Releases_](https://github.com/utrustdev/utrust-for-woocommerce/releases) and edit the new release:
    1. Copy the version changes from the `CHANGELOG.md` to the message body
    2. Click `Publish release`
5. Proceed with uploading the new version to SVN repo

NOTES:
* `.wordpress-org` folder contains the assets that will be automatically uploaded to the Wordpress SVN repo `assets` folder. 