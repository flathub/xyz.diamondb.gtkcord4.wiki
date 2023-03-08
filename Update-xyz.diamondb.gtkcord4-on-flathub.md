```bash
# enable notifications for new releases to timely update the flatpak
git clone git@github.com:flathub/xyz.diamondb.gtkcord4.git && cd xyz.diamondb.gtkcord4
git clone https://github.com/diamondburned/gtkcord4.git
flatpak-go-mod ./gtkcord4 # [1]
cat go.mod.yml >> xyz.diamondb.gtkcord4.yml # and edit the file
cd gtkcord4 && git apply ../metainfo.patch
git diff > ../metainfo.patch # update the xml beforehand
flatpak-builder build xyz.diamondb.gtkcord4.yml --user --install
# watch anime, it compiles in the duration of one episode
flatpak run --branch=master xyz.diamondb.gtkcord4
# if you can login and everything is fine
flatpak uninstall xyz.diamondb.gtkcord4 # and choose "master (user)"
```