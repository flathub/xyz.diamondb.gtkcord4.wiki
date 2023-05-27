# Prerequisites
After doing this once you do not need to do this again.

1. install `flatpak-builder` with your package manager if not already installed
2. `flatpak install org.gnome.Sdk/x86_64/43 org.freedesktop.Sdk.Extension.golang` if not present
2. install `flatpak-go-mod` [(🔗️)](https://github.com/flatpak/flatpak-builder-tools/blob/c60dcb2dcd504dd87491d0b6cca8317d624b51b3/go-modules/README.md#usage) if not already installed: `go install github.com/dennwc/flatpak-go-mod@latest`
3. [enable notifications](https://github.com/diamondburned/gtkcord4) for new releases to timely update the flatpak

![image](https://user-images.githubusercontent.com/111794344/223723983-156c0a00-b6dd-4b73-a1be-9ba935eac813.png)

# Update flatpak
1. clone this repo and latest upstream release
```bash
git clone git@github.com:flathub/xyz.diamondb.gtkcord4.git && cd xyz.diamondb.gtkcord4
git checkout -b version_update
git clone https://github.com/diamondburned/gtkcord4.git # --branch=v0.0.10 (latest tag if != latest commit)
```

2. update go modules
```bash
$GOBIN/flatpak-go-mod ./gtkcord4
cat go.mod.yml >> xyz.diamondb.gtkcord4.yml
```

3. edit `xyz.diamondb.gtkcord4.yml`, **fix indentation**, **update sources: tag:**, remove everything between `# Workaround for Go modules...` around line 42 all the way to just before the freshly appended go modules stuff

4. update the metainfo/appdata .xml file
```bash
cd gtkcord4 && git apply ../metainfo.patch
$EDITOR xyz.diamondb.gtkcord4.metainfo.xml
```
- copy and update the latest `<release>` tag with the latest version, timestamp from hovering over the fuzzy timestamp in the top left on the  [release](https://github.com/diamondburned/gtkcord4/releases) page, and the tag version in the url
- add the changes back into the flatpak folder
```bash
git diff > ../metainfo.patch
```

5. build
```bash
cd .. && flatpak-builder build xyz.diamondb.gtkcord4.yml --user --install
```
- Watch your favorite anime or something, it takes about one episode to compile.
- If it fails, make fixes and run the above command again, appending `--force-clean`. 

6. test build
```bash
flatpak run --branch=master xyz.diamondb.gtkcord4
```
- login, click, send stuff
- if everything works,
```bash
flatpak uninstall xyz.diamondb.gtkcord4 # and choose "master (user)"
```

# Upload to flathub
if you are a maintainer then you do not need to fork the repo, just do
```bash
git add .
git status # check if files are correct
git diff --staged # double check if changes are correct
git commit -m "update to v0.0.10" # replace with latest
git push --set-upstream origin version_update
```
Create a PR from `version_update` to `master`. Once flathub bot finishes compiling, squash and merge.