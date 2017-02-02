Welcome to the sana.mds wiki!

[[API Docs|APIs]]

### Reloading MDS in Blake's Digital Ocean

- Make sure you're `root`
- Run `ln -sfn /home/sana/git/sana.mds/src/mds/ /opt/sana/sana.mds/mds` (assuming you only changed stuff in `mds` folder)
- Create setting files
```
cp /opt/sana/sana.mds/mds/settings.py.tmpl /opt/sana/sana.mds/mds/settings.py
cp /opt/sana/sana.mds/mds/local_settings.py.tmpl /opt/sana/sana.mds/mds/local_settings.py
```
- Run DB config 
```
cd /opt/sana/sana.mds
python manage.py syncdb
python manage.py collectstatic
```
- Run `service apache2 reload`
- Check apache logs in `/var/log/apache2/error.log` to make sure apache is reloaded

### Running Tests in Blake's Digital Ocean

- Make sure you reloaded `mds` so that the symlink in `/opt/sana/` is fresh
- Run `python /opt/sana/sana.mds/manage.py test mds.tests`