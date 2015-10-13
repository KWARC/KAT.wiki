###I was able to successfully install KAT, but when I run 'grunt run' and go to <localhost:3000> I only see a mathematical document on conformal equivalences. How do I start annotating ? ###

If you don't see an extended sidebar on the right-hand side it might be that there are problems with your browser. You should then try to open the page in a different browser and see if you notice any changes. Further, be aware that Chrome doesn't display MathML properly, so you might want to use Firefox.

The document you see is the default document we use for testing. You should be able to find it in the KAT/content folder.

###How does annotating work?###
After you highlight text you want to annotate you need to right click onto the area you highlighted and choose what kind of annotation you want to declare. Make sure you are in "Annotation mode" (you can change the mode at the top of the sidebar). You should then see an option window in the sidebar for the chosen annotation.

###How do I save annotations?###
Since we don’t actually store the annotations you made you need the "Export annotation" button to retrieve the annotations in RDF-format. You can then plug them back in later by copying the RDF into the dialog on "Import Annotations".

###when I annotate a symbol and enter a symbol name, clicking on save does not work, I can only cancel my way ouf of the dialogue.###
Make sure you entered valid content into the dialog fields. You can only click save if the annotation fulfils the requirements in the KAnnSpec (you can also click on the question mark next to the input field). The input fields should have a green/red frame on valid/invalid input.