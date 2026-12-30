# Gridfinity Drawer Planner

*[Version française](README.fr.md)*

Plan a kitchen drawer with Gridfinity bins before you print anything. Enter your drawer size, place the bins on a top view drawn to scale, and get the exact list of files to print.

![Top view of a drawer filled with Gridfinity bins](docs/screenshot.jpg)

## What it does

- **Build it yourself**: drag blocks into the drawer, then move, rotate, resize, rename, duplicate or remove them.
- **Automatic layouts**: choose how many bins of each type you need and browse up to 24 layouts that fill the drawer.
- **Real parts only**: every bin matches a file of the model, including curved openings (a, b, c), double bins and half bins.
- **Print list**: file names and quantities, ready to copy, for the bins **and the baseplates**, with a baseplate layout sized for your printer bed and the margins to fill.
- **English and French**, on desktop and phone.

## Use it

Open `index.html` in a browser. There is nothing to install or build.

1. Enter the width, depth and height of your drawer in millimetres, measured at the bottom.
2. Place your bins, or start from an automatic layout and choose "Edit this layout by hand".
3. Copy the list and download the files from MakerWorld (links below).

One grid cell is 42 mm (4.2 cm). Your layout is saved in your browser only, so it does not follow you to another device.

The page loads its font from Google Fonts. Without a connection it uses a system font and still works.

### The 99.5% option

If your drawer is only a millimetre or two short of one more row, this option scales the grid to 99.5% in X and Y. Apply the same scale to **every** bin and baseplate, keep Z at 100%, and test one plate first.

## Host it with GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`.

## Credits

This tool contains **no 3D files**. Download the models from their authors:

| Model | Author | Licence shown on MakerWorld |
|---|---|---|
| [Ultimate Gridfinity Kitchen Drawer Organizer v2](https://makerworld.com/en/models/3033870-ultimate-gridfinity-kitchen-drawer-organizer-v2) | Valorian | Standard Digital File License |
| [Gridfinity Superlight Baseplates](https://makerworld.com/en/models/26565-gridfinity-superlight-baseplates) | KYZ Design | CC BY-NC-SA |
| [Superlight Baseplates - Half Grid Edge](https://makerworld.com/en/models/100302-gridfinity-superlight-baseplates-half-grid-edge) | KYZ Design | CC BY-NC-SA |

Gridfinity was created by Zack Freedman.

This is an unofficial project, not affiliated with or endorsed by these authors.

## Contributing

Issues and pull requests are welcome. Please do not add STL, 3MF or STEP files from these models: the organizer's licence does not allow sharing them.

## Licence

The code is under the [MIT licence](LICENSE). It does not cover the 3D models, which keep their own licences.
