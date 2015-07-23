  * Install Quick Fix Scout. (See [how to install Quick Fix Scout](https://github.com/brunyuriy/quick-fix-scout/wiki/Installation).)
  * Open Eclipse and create a new project called "QFS Tutorial".
  * Create a new `class` called `QFSTutorial` in the `default` package.
  * Copy and paste the following code:
```
  public class QFSTutorial 
  {
      private string name = "Hello World";
  }
```
> You will see: <br> <br>
<blockquote><img src='https://github.com/brunyuriy/quick-fix-scout/wiki/QFS_Tutorial_Code1_with_annotations.png' />
</blockquote><ul><li>Note that:<br>
<ol><li><code>string</code> is underlined, indicating a compilation error.<br>
</li><li>On the left of line 3, a red icon with an X indicates that Eclipse can suggest fixes for this compilation error.<br>
</li><li>At the top, a <code>*</code> precedes <code>QFSTutorial</code>, indicating the file is unsaved.<br>
</li></ol></li><li>Invoke Quick Fix by clicking on the red icon with an X on the left of line 3.  Quick Fix Scout will save the file (the <code>*</code> will disappear) and the Quick Fix dialog will open:<br>
</li></ul><blockquote><img src='https://github.com/brunyuriy/quick-fix-scout/wiki/QFS_Tutorial_QFD1_with_annotations.png' />
</blockquote><ul><li>Note three changes as compared to the same dialog without Quick Fix Scout: <a href='Hidden comment: 
[https://github.com/brunyuriy/quick-fix-scout/wiki/QFS_Tutorial_Eclipse_QFD1.png]
'></a><br>
<ol><li>Each Quick Fix suggestion has a number (in parentheses) on the left that indicates how many compilation error will remain after applying this suggestion.  For example, the suggestion <code>Change to 'String'</code> will fix all compilation errors.  ("N/A" or "?" indicate that Quick Fix Scout could not compute the number.)<br>
</li><li>The suggestions are sorted by the number of errors they fix.<br>
</li><li>Suggestions that fix at least one error are <font color='green'>green</font>.  Suggestions that fix no errors are black.  Suggestions that introduce new errors are <font color='red'>red</font>.</li></ol></li></ul>

Quick Fix Scout can also add new suggestions:<br>
<ul><li>Adding a method to <code>QFSTutorial</code>:<br>
<pre><code>  public class QFSTutorial<br>
  {<br>
      private string name = "Hello World";<br>
  <br>
      public void setName(String newName) {<br>
          name = newName;<br>
      }<br>
  }<br>
</code></pre>
</li></ul><blockquote>You will see: <br>
<blockquote><img src='https://github.com/brunyuriy/quick-fix-scout/wiki/QFS_Tutorial_Code2.PNG' />
</blockquote><ul><li>

<ul><li>Invoke Quick Fix on the second compilation error by clicking on the red icon with an X on the left of line 6.  The Quick Fix dialog will open:</li></ul>

<a href='Hidden comment: 
Below is carefully crafted so that two images would fit into one line. Do not play with the settings.
<img src="https://github.com/brunyuriy/quick-fix-scout/wiki/QFS_Tutorial_QFD2_with_annotations.png" width=389 /><img src="https://github.com/brunyuriy/quick-fix-scout/wiki/QFS_Tutorial_Eclipse_QFD2.png" width=363 align="top"/>
'></a><br>
<blockquote><img src='https://github.com/brunyuriy/quick-fix-scout/wiki/QFS_Tutorial_QFD2_with_annotations.png' />
</blockquote><ul><li>The top suggestion is a new suggestion that you would not see without Quick Fix Scout.  Quick Fix Scout found that this suggestion existed for elsewhere in the project, but fixed this error, and more errors than all other local suggestions.  Quick Fix Scout makes it clear that this this suggestion is not local in two ways:<br>
<ol><li>adding the file name, line number, and character number (<code>QFSTutorial.java:3:13</code>) after the (0) to indicate from where the suggestion came.  (If Quick Fix Scout has trouble computing this location, the (0) will be followed by "!".)<br>
</li><li>adding extra context information. For example, here, instead of just saying <code>"Change to 'String'"</code>, the suggestion says <code>"Change 'string' to 'String'"</code>.<br>
</li></ol></li><li>Select the <code>"Change 'string' to 'String'"</code> suggestion to fix all compilation errors and complete the tutorial. Congratulations, you have killed two birds (compilation errors) with one stone (suggestion)!</li></ul>

<h1>Troubleshooting</h1>
<ul><li>Please note that Quick Fix Scout does not work when you hover your mouse on the compilation error.<br>
</li><li>If any part of the tutorial fails, make sure Quick Fix Scout is installed and configured correctly.  See <a href='https://github.com/brunyuriy/quick-fix-scout/wiki/Installation'>how to install Quick Fix Scout</a>.<br>
</li><li>Sometimes, Quick Fix Scout may take a few seconds to update the Quick Fix dialog.  Be patient.<br>
</li><li>See <a href='https://github.com/brunyuriy/quick-fix-scout/wiki/Troubleshooting'>general Quick Fix Scout troubleshooting guidelines</a>.