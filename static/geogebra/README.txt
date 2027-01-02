GeoGebra Math Apps 5.4.933.1, as a Plantoir class website carries it (#578).

Made with GeoGebra(R) - https://www.geogebra.org

Licence (https://www.geogebra.org/license): GeoGebra's apps are free to use for
NON-COMMERCIAL purposes, with the notice "Made with GeoGebra(R)" and a link to
https://www.geogebra.org. The engine's code is GeoGebra's source code, licensed under
the EUPL 1.2 (https://interoperable-europe.ec.europa.eu/collection/eupl/eupl-text-eupl-12);
the six changes listed below are modifications made, and redistributed, under the
EUPL 1.2, and GeoGebra's source is at https://github.com/geogebra/geogebra. The style and
interface files are CC BY-NC-SA 4.0, and the engine used with them as GeoGebra's product
stays under GeoGebra's non-commercial licence. Copyright (C) GeoGebra GmbH. Sketches
uploaded to geogebra.org are CC BY-NC-SA 4.0 and are credited to their author where
they are shown.

Source: https://download.geogebra.org/installers/5.4/geogebra-math-apps-bundle-5-4-933-1.zip
SHA-256 of that zip: 409095947e065bce5bde20b8a6d56a60e2b3cb3cce6947e817a802513515ec0c

Kept: deployggb.js, HTML5/5.0/css/ and HTML5/5.0/web3d/.
Removed: the 83 language files (web3d/js/properties_keys_*.js; English is built in),
web3d/html/ (sign-in callbacks), web3d/sworker-locked.js, web3d/web3d.nocache.mjs,
and the web/, webSimple/ and GeoGebra.html copies a site does not use.

Changed: six exact text replacements, so the engine loads under a published site's
content security policy and survives the site's page navigation:
  1. HTML5/5.0/web3d/web3d.nocache.js: the main file loads as a same-origin <script src>, never as inline text
  2. HTML5/5.0/web3d/web3d.nocache.js: a deferred fragment (CAS, 3D) is run with eval, never as an inline <script>
  3. HTML5/5.0/web3d/web3d.nocache.js: the loader's hidden frame goes under <html>, which Quartz's page navigation keeps (it replaces <body>, and took the frame with it)
  4. HTML5/5.0/web3d/29EB0586CD5B749E221F6BB019F1B206.cache.js: a resource GeoGebra adds to <head> is kept inert (its id still answers 'already added?') and run with eval, never as an inline <script>
  5. HTML5/5.0/web3d/29EB0586CD5B749E221F6BB019F1B206.cache.js: saving a sketch zips on the page, never in a blob: worker
  6. HTML5/5.0/web3d/29EB0586CD5B749E221F6BB019F1B206.cache.js: opening a sketch unzips on the page, never in a blob: worker
