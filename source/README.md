Editable source for the Duo Songbook app (includes the Firebase library).

Build the live app.js from it:

    npx esbuild source/app.src.js --minify --format=esm --target=safari15 --outfile=app.js

Then bump VERSION in sw.js so devices pick up the update.
