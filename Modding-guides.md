## Preparing your game for modding
This tool has only been tested on the GOG and original PC versions of the game. Master Collection might work assuming the file formats did not change. Original PS1 version uses the same formats for models and textures, but different containers for game data.

0) Patch your game with https://mgs.w00ty.com/mgs1/launcher for general QOL improvements.
1) Unpack the `stage.mgz` file in the game install directory. It's just a renamed `.zip` file, so any standard tool (e.g. 7-Zip) will work.
2) Change files according to other guides.
3) Update the files inside `stage.mgz` and launch the game.

The following tutorials will use the Snake model as an example, but the process should be applicable to all supported assets.

## Archive unpacking / repacking
1) Using `MetalMintSolid.exe dar extract "stage/init_jim/res_tex1.dar" "res_tex1"` extract the contents of the `res_tex1.dar` into the folder `res_tex1`.
2) This will also create a file called `order.txt` inside the output folder, containing the order of files in the archive. During my testing I had problems when files were included in a different order, but that might have been just a different bug.
3) Change any of the assets.
4) Repack the archive with `MetalMintSolid.exe dar pack "res_tex1" "res_tex1_modified.dar"`, the `order.txt` file will be automatically used if present, otherwise it can be specified with the ` --order` switch.

## Texture swapping
MGS uses PCX images for textures, which is supported format in multiple regular tools like `imagemagick`. These tools can be used for conversion from PCX to anything, **but not the other way around, due to MGS specific metadata**.
1) Using `MetalMintSolid.exe pcx decode "sna_face.pcx" "sna_face.png"` convert Snake's face texture to a regular PNG.
2) Save a copy of the original textures for MGS metadata
3) Edit the image (see limitations below)
4) Convert the image pack to PCX with `MetalMintSolid.exe pcx encode --metadata "original/sna_face.pcx" "sna_face.png" "sna_face.pcx"`. The `--metadata` option takes a path to the original texture that is being replaced. This will copy internal MGS info from the original into the edited texture. Manually changing the metadata is not supported yet.

### Due to technical limitations, there are several restrictions on how the image can be edited:
- Texture size should stay the same unless you want to manually rearrange the texture position in VRAM (px, py)
- Most textures are limited to a palette of 16 colors
- If targeting the PC version this can be any 16 colors, if PS1 then this palette will be shared with every texture sharing its CLUT coordinates (cx, cy).
- Pure black (0, 0, 0) is treated as transparent

## Model swapping
TODO: Finish guide