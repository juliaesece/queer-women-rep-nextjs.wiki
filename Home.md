Welcome to the queer-women-rep-nextjs wiki! The code for Everything Sapphic.

The app is built in NextJS, Typescript and MongoDB.

Quick NextJS refresher: folders are routes, so the `./books/` folder for instance contains the code for the books URL. There are some exceptions to this. If the directory name is prefaced with `_` or wrapped in parenthesis, it's private/for organisation purposes. It being prefaced with @ indicates it's a parallel route, which is convenient for the modals. Finally, folder names wrapped in [] are dynamic routes.

There are layout pages and "normal" pages.

Most of the general use server actions are in `utils`, although I do find it preferable to put it in a `_actions` folder when possible.

`supercategory` refers to "TV Shows" or "movies".

The main important types are `Person` and `Couple`, although there are `Search` and `Short` variations for this.
