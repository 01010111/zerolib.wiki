### Step One: Merge dev into master

- Make sure it passes Travis-ci

### Step Two: Create new release

- Create new release on github
- List changes in release notes

### Step Three: Push to haxelib

in `haxelib.json`:
- update `version`
- update `releasenote`

`haxelib submit`