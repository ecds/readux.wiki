Readux has two sets of annotations:
Case 1:  OCR Text as Annotations on a IIIF canvas/image
Case 2:  Scholarly commentary annotations on OCR Text.

I'm working so hard to figure out the *right* way to model both of these sets of annotations in the IIIF manifest and using the web annotation standard because I think if we get it right we can use the same manifest for all 3 reading/publishing use cases:  Readux, IIIF Export, and Jekyll.

Case 1a -- the OCR text annotations -- is common in IIIF and straightforward.  The body of the annotation is the OCR text as text (TODO argue over html vs text); the target is either an svgSelector or a FragmentSelector as svg (i.e. svgView(viewBox(50,50,640,480)) ) that specifies the box the OCR text belongs to.

Case 1b is the selectable OCR text that Readux (and Readux only of our 3 publishing platforms) displays.  Possibly this could be combined with Case 1a if we resolve text vs html for the body.

We should define how this works in each of our reading/publishing use cases:
1)  Readux
See prototype at Readux 2 by toggling on annotations and choosing the ocrToolTip, then selecting text on the image.
2)  Mirador (or other IIIF viewers that support annotations)
See "The Biocrats" example at https://projectmirador.org/demo/advanced_features.html
3)  Jekyll
To be defined.

Case 2 -- Scholarly commentary annotations on OCR Text
note:  I have serious concerns about the UI of *creating* these annotations in Readux, but that's outside the scope of this discussion.

note 1:  We could also treat the OCR text as a "resource" which is the body of the annotation in case 1, and the target in case 2.  I'm not sure if that helps anything or not, other than not duplicating the ocr text entry in the backend database.  Although overlapping text would have to be considered.

note 2:  overlapping ocr text as targets could be addressed using the RangeSelector https://www.w3.org/TR/annotation-model/#range-selector


How do Case 1 and Case 2 work together in the reading/publishing use cases?
1)  Readux
to be defined(?)
2)  Mirador 
2 Layers -- one for OCR Text and one for Scholarly Commentary.  End use can turn on or off each layer as desired.  Need to find a good 2 layered example to show.  Test it against Mirador 3.
3)  Jekyll
To be defined.