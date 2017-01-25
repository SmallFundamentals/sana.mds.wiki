Welcome to the sana.mds wiki!

[[API Docs|APIs]]

### Reloading MDS in Blake's Digital Ocean

1. Make sure you're `root`
2. Run `ln -sfn /home/sana/git/sana.mds/src/mds/ /opt/sana/sana.mds/mds` (assuming you only changed stuff in `mds` folder)
3. Run `service apache2 reload`
4. Check apache logs in `/var/log/apache2/error.log` to make sure apache is reloaded