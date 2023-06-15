<p style="line-height: 2; text-align: justify;"><span style="color: #3598db;"><a style="text-decoration: none; color: #3598db;" href="https://www.compdf.com/" target="_blank" rel="noopener"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">ComPDFKit</span></a></span><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;"> SDK provides you with a wide range of features that allow you to create and edit PDF forms. We will introduce ComPDFKit through the following parts:</span></p>
<p style="line-height: 2;">&nbsp;</p>
<p style="line-height: 2;"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;- How to integrate ComPDFKit.</span></p>
<p style="line-height: 2;"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;- The differences and scenarios between different form fields.</span></p>
<p style="line-height: 2;"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;- The methods to create, edit, delete, fill out, or save forms by Javascript.</span></p>
<p style="line-height: 2;"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;- Extended user permissions.</span></p>
<p style="line-height: 2; text-align: justify;"><br /><br /></p>
<h2 dir="ltr" style="line-height: 2;"><strong><span style="font-family: arial, helvetica, sans-serif; font-size: 36px;">Integration</span></strong></h2>
<p style="line-height: 2; text-align: justify;">&nbsp;</p>
<p style="line-height: 2; text-align: justify;"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">If you want to create and edit PDF form fields on the Android platform, you could choose to integrate the SDK which has the functionalities to help with the PDF forms like ComPDFKit. <span style="color: #3598db;"><a style="color: #3598db;" href="https://www.compdf.com/guides/android/compdfkit-pdf-sdk/make-an-android-app" target="_blank" rel="noopener">Here</a></span> are the steps to integrate our ComPDFKit PDF SDK on Android platform.</span></p>
<p style="line-height: 2; text-align: justify;"><br /><br /></p>
<h2 dir="ltr" style="line-height: 2;"><strong><span style="font-family: arial, helvetica, sans-serif; font-size: 36px;">Form Fields: Differences and Scenarios</span></strong></h2>
<p style="line-height: 2; text-align: justify;">&nbsp;</p>
<p style="line-height: 2;"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;- <strong>Text Fields</strong>: </span><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">Text Fields are used to capture free-form text from users and may be single or multi-line. Any text entered into a Text Field is automatically saved in one line per field entry when the application is first launched, even if the user does not close or save their document. This allows you to collect the free descriptional text.</span></p>
<p style="line-height: 2;"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;- <strong>Check Boxes</strong>: </span><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">Check Boxes are used for yes/no responses from users or multiple-choice answers from categories. The color, style, and the name can be set according to your program.</span></p>
<p style="line-height: 2;"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;- <strong>Radio Buttons</strong>: </span><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">Radio Buttons are similar to Check Boxes except that they allow only one selection at a time (unlike Check Boxes where multiple selections are allowed). So, Radio Buttons always are used to let others choose one option among groups of two or more options.</span></p>
<p style="line-height: 2;"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;- <strong>List Boxes</strong>: </span><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">List box is a list of choices that can be used for multiple selections. The options in this list can be edited, deleted, and added to as needed.</span></p>
<p style="line-height: 2;"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;- <strong>Combo Boxes</strong>: </span><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">Combo Box is a combination of drop-down lists and text boxes. It can be used for selecting a right selection. You can select one option or type the option you want to choose.</span></p>
<p style="line-height: 2;"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;- <strong>Push Button</strong>: </span><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">A Push Button is a button that can be clicked to trigger an action. The action can be jumping to specific page or opening a web link.</span></p>
<p style="line-height: 2;"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;- <strong>Signature</strong>: </span><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">A Signature Field is a small box where you can enter text or draw a line with your mouse to show your signature. This field is used for legal documents and agreements.</span></p>
<p style="line-height: 2; text-align: justify;"><br /><br /></p>
<h2 dir="ltr" style="line-height: 1.4;"><strong><span style="font-family: arial, helvetica, sans-serif; font-size: 36px;">Creating &amp; Deleting Form Fields programmatically</span></strong></h2>
<p style="line-height: 2; text-align: justify;">&nbsp;</p>
<p style="line-height: 2; text-align: justify;"><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">You can create, edit, and delete form fields in JavaScript with ComPDFKit using the&nbsp;</span><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;"> </span><em><span style="box-sizing: border-box; border: 0px solid #e5e7eb; margin: 0px; color: #6a6f77; font-size: 16px; orphans: 4; text-align: start; white-space: pre-wrap; word-spacing: 1px; background-color: #f8faff;"><span class="md-pair-s" style="box-sizing: border-box; border: 0px solid #e5e7eb; --tw-ring-inset: var(--tw-empty, ); --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(59,130,246,0.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; margin: 0px;" spellcheck="false"><code style="box-sizing: border-box; border: 1px solid #e7eaed; --tw-ring-inset: var(--tw-empty, ); --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(59,130,246,0.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; margin: 0px; font-size: 1em; font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', 'Courier New', monospace; vertical-align: initial; background-color: #f3f4f4; padding: 0px 2px;">addAnnotation</code></span></span></em><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;"> or </span><em><span style="box-sizing: border-box; border: 0px solid #e5e7eb; margin: 0px; color: #6a6f77; font-size: 16px; orphans: 4; text-align: start; white-space: pre-wrap; word-spacing: 1px; background-color: #f8faff;"><span class="md-pair-s" style="box-sizing: border-box; border: 0px solid #e5e7eb; --tw-ring-inset: var(--tw-empty, ); --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(59,130,246,0.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; margin: 0px;" spellcheck="false"><code style="box-sizing: border-box; border: 1px solid #e7eaed; --tw-ring-inset: var(--tw-empty, ); --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(59,130,246,0.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; margin: 0px; font-size: 1em; font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', 'Courier New', monospace; vertical-align: initial; background-color: #f3f4f4; padding: 0px 2px;">deleteAnnotation </code></span></span></em><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">methods of the </span><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">&nbsp;</span><em><span style="box-sizing: border-box; border: 0px solid #e5e7eb; margin: 0px; color: #6a6f77; font-size: 16px; orphans: 4; text-align: start; white-space: pre-wrap; word-spacing: 1px; background-color: #f8faff;"><span class="md-pair-s" style="box-sizing: border-box; border: 0px solid #e5e7eb; --tw-ring-inset: var(--tw-empty, ); --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(59,130,246,0.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; margin: 0px;" spellcheck="false"><code style="box-sizing: border-box; border: 1px solid #e7eaed; --tw-ring-inset: var(--tw-empty, ); --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(59,130,246,0.5); --tw-ring-offset-shadow: 0 0 transparent; --tw-ring-shadow: 0 0 transparent; --tw-shadow: 0 0 transparent; margin: 0px; font-size: 1em; font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', 'Courier New', monospace; vertical-align: initial; background-color: #f3f4f4; padding: 0px 2px;">CPDFPageView</code></span></span></em><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">&nbsp;object. The following example shows how to add a text field, edit, and delete programmatically.</span></p>
<p style="line-height: 2; text-align: justify;">&nbsp;</p>
<pre class="language-java"><code>CPDFTextWidget textWidget = (CPDFTextWidget) tpdfPage.addFormWidget(CPDFWidget.WidgetType.Widget_TextField);
if (textWidget == null || !textWidget.isValid()) {
    return false;
}


textWidget.setFontName(CPDFTextAttribute.FontNameHelper.Font_Default_Type);
textWidget.setFontSize(12);
textWidget.setMultiLine(false);
textWidget.setFontRGBColor(Color.BLACK);
textWidget.setWidgetBgRGBColor(Color.WHITE);
textWidget.setWidgetBorderRGBColor(Color.BLACK);
textWidget.setJustification(CPDFTextAlignment.ALIGNMENT_LEFT);
textWidget.setTextFieldSpecial(false);
textWidget.setBorderWidth(0);
textWidget.setWidgetBorderStyle(CPDFWidget.BorderStyle.BS_Solid);


textWidget.setFieldName(String.format("ComPDFKit-%d", System.currentTimeMillis()));
RectF drawRect = new RectF(0,0,100,100);
RectF rect = new RectF();
TMathUtils.scaleRectF(drawRect, rect, 1 / pageView.getScaleValue());
RectF size = readerView.getPageNoZoomSize(pageView.getPageNum());
if (size.isEmpty()) {
    return false;
}
rect.set(tpdfPage.convertRectToPage(readerView.isCropMode(), size.width(), size.height(), rect));
textWidget.setRect(rect);
textWidget.updateFormAp();

                
//add an annotation of text box form
CPDFBaseAnnotImpl annotImpl = pageView.addAnnotation(textWidget, true);


//edit the annotation
pageView.createInputBox(annotImpl, ContextMenuType.Edit);


//delete the annotation
pageView.deleteAnnotation(annotImpl);</code></pre>
<p style="line-height: 2; text-align: justify;"><br /><br /></p>
<h2 dir="ltr" style="line-height: 2; text-align: justify;"><strong><span style="font-family: arial, helvetica, sans-serif; font-size: 36px;">Conclusion</span></strong></h2>
<p style="line-height: 2; text-align: justify;"><br /><span style="font-family: arial, helvetica, sans-serif; font-size: 18px;">ComPDFKit is a powerful, lightweight PDF library that allows you to create, edit and manipulate PDF files using JavaScript. If you are looking for a simple and easy-to-use toolkit to perform tasks such as adding or removing form fields on an Android device, then <span style="color: #3598db;"><a style="color: #3598db;" href="https://www.compdf.com/contact-sales" target="_blank" rel="noopener">contact</a></span> the ComPDFKit team.</span></p>