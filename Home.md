Welcome to the restructure-dialects wiki! To download, click here:
https://github.com/pconstrictor/restructure-dialects/releases

This is a plugin (or 'macro') for FLEx (FieldWorks Language Explorer) which enables a multi-dialect project to easily switch which dialect is the reference dialect (i.e. the one that is sorted by and gets the main entries). In other words, it allows a lexicon arranged around dialect A, with dialect B's wordforms as variants, to be re-arranged around dialect B, with dialect A's wordforms as variants.

DISCLAIMER: This is a new tool, so please test carefully with your specific data and back up frequently. NO WARRANTY, NO LIABILITY.

HACK: This solution is not ideal. For the sake of links (esp. with interlinear) it would be better to instead swap everything *except* for Lexeme, Dialects, and Citation.

There are constraints on how you have to manage your project, the main ones being:
- Put your dialect label in Summary Definition. (Necessary because in FLEx Dictionary Config few other fields can be included as a label on a link--a link to a main entry, variant, cross-reference, etc.)
- Don't put anything other than Lexeme Form and Summary Definition into variant entries, since their headwords can get swapped around. Use the main entry instead. NOTE: it would be better if this addon included Citation Form too.
- Not yet tested with interlinear (in the Texts and Words area). It should work ok as long as you link analyses directly to main entries and not to variants. Then, before publishing a given text in dialect B, make sure it doesn't use A's wordforms in the morpheme line, it may need to be sorted/organized by B (i.e. run the macro set to "BA").
- Interlinear will always see all dialects.

Once the DLL is downloaded, unblocked, and copied into the FLEx folder, it should show up in the Tools menu:

![Menu item](https://github.com/pconstrictor/restructure-dialects/blob/master/doc/FlexDialectsMacroMenu.png)

Click "Restructure dialectal variants" and a dialog will appear. In the examples below, the project was originally sorted/organized as "NSW", i.e. giving the "N" dialect priority, then "S", then "W". Then the user changed it to "SNW" using the macro.

![Run macro](https://github.com/pconstrictor/restructure-dialects/blob/master/doc/FlexDialectsMacro.png)

![Result](https://github.com/pconstrictor/restructure-dialects/blob/master/doc/FlexDialectsMacro2.png)

Below are images of the 'before' and 'after', limited to a small subset of the database.

Full lexicon (NSW):

![NSW](https://github.com/pconstrictor/restructure-dialects/blob/master/doc/exampleNSW.png)

After running the macro, it becomes... 

Full Lexicon (SNW):

![SNW](https://github.com/pconstrictor/restructure-dialects/blob/master/doc/exampleSNW.png)

At that point, an S-only lexicon can also be published using FLEx’s built-in features alone. (Use filters and Bulk Edit List Choice to remove non-S entries from the main publication, and use Tools, Configure Dictionary to turn off the dialect labels.)

Lexicon’s S entries (lexicon is still SNW):

![S](https://github.com/pconstrictor/restructure-dialects/blob/master/doc/exampleS.png)

Details about the logic used (these examples assume the macro was asked to produce 'SNW'):
* variants ('SW', 'S', 'N') of an 'NW' main entry: the 'SW' variant wins. ('SW' is more complete than 'S'.)
* variant ('N') of a 'W' main entry: the 'N' variant wins. (Since the control is 'SNW', not 'SWN'.)
* variants ('SNW', 'S', 'SN') of an 'S' main entry: no change. ('SNW' is best, but the main entry is 'good enough'.)
* variant ('S') of an unmarked main entry: no change. (We don't know enough.)


