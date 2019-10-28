<h1>METS Java Toolkit, Version 1.5</h1>

<table class="menu">
<tr>
<td class="inactive"><a class="menu" href="/web/20160429161508/http://hul.harvard.edu/mets/">Home</a></td>
<td class="active">News</td>
<td class="inactive"><a class="menu" href="doc">Documentation</a></td>
<td class="inactive"><a class="menu" href="download.html">Download</a></td>
<td class="spacing">&nbsp;</td>
</tr>
</table>

<h1>METS Java Toolkit News</h1>

<h2>1 Releases</h2>

<ul>
<li> Version 1.5.2 (2006-07-03)
<p>
<ul>
<li>Add the PREMIS metadata enumeration type [OIS bug #1530]
<li>Permit empty elements to be serialized with end tags [OIS bug #1531]
</ul>
</p>

<li> Version 1.5.1 (2006-04-03)
<p>
<ul>
<li>Conformance with METS 1.4 and 1.5 schemas [OIS bug #1379, 1380]
<li>Permit reading of an empty <filegrp/> element [OIS bug #1378]
<li>Correct bug reading <area> element [OIS bug #1378]
</ul>
</p>

<li> Version 1.3.9 (2005-11-29)
<p>
<ul>
<li>Enforce a single name/value pair for attributes of type IDREF
[OIS bug #1231]<br>
(Affecting the Area, Fptr, and SmLink classes)
</ul>
</p>

<li> Version 1.3.8 (2005-09-26)
<p>
<ul>
<li> Correct error with ID/IDREF validation where an ADMID IDREF refers
to a TechMD section (or one of its siblings) rather than an AdmSec
[OIS bug #1101]
<li>  Use fully package-qualified references to
<tt>edu.harvard.hul.ois.mets.helper.Enum</tt> to avoid namespace collision
with the standard Java <tt>Enum</tt> class [OIS bug #1110]
</ul>
</p>

<li> Version 1.3.7 (2005-07-28)
<p>
<ul>
<li> Add option to suppress the XML declaration [OIS bug #989]. New method:
<blockquote>
<tt>Mets.writer(MetsWriter w, boolean noXmlDecl);</tt>
</blockquote>
<li> Add options to suppress the METS, XLink, and XSI namespaces and
schemas from appearing in the <mets> element [OIS bug #989]. New
constructor and method:
<blockquote>
<tt>Mets.Mets(boolean noSchema);</tt><br>
<tt>Mets.reader(MetsReader r, boolean noSchema);</tt>
</blockquote>
</ul>
</p>

<li> Version 1.3.6 (2005-06-24)
<p>
<ul>
<li> Allow entity and character references to appear anywhere in
attribute values or PCDATA, including the initial character position
[OIS bug #923]
</ul>
</p>

<li> Version 1.3.5 (2005-04-29)
<p>
<ul>
<li> Correct bug reading entity references in MetsReader.getText ()
[OIS bug #723]
</ul>
</p>

<li> Version 1.3.4 (2005-03-04)
<p>
<ul>
<li>Enhancement [OIS bug #568] to add "no escape" versions of the
<tt>MetsWriter.attribute()</tt> and <tt>attributeValue()</tt> methods,
to permit specification of attributes with pre-escaped text values
</ul>
</p>

<li> Version 1.3.3 (2005-01-21)
<p>
<ul>
<li> Bug fix [OIS bug #175] decode method in Base64 class now handles
whitespace accurately
<li> Allow namespace declarations by all
relevant elements (e.g., <tt>&lt;mets&gt;</tt>, <tt>&lt;dmdSec&gt;</tt>,
<tt>&lt;amdSec&gt;</tt>, <tt>&lt;techMD&gt;</tt>,
<tt>&lt;rightsMD&gt;</tt>, <tt>&lt;sourceMD&gt;</tt>,
<tt>&lt;digiprovMD&gt;</tt>, <tt>&lt;mdWrap&gt;</tt>, <tt>&lt;fileSec&gt;</tt>,
<tt>&lt;fileGrp&gt;</tt>, <tt>&lt;file&gt;</tt>, <tt>&lt;FContent&gt;</tt>,
<tt>&lt;xmlData&gt;</tt>
<li> Use the "official" XLink namespace URI
<tt>&lt;http://www.w3.org/1999/xlink&gt;</tt>  rather than the
URI defined in the METS schema
</ul>
</p>

<li> Version 1.3.2 (2004-07-06)
<p>
<ul>
<li> Bug fix [OIS bug #156] to allow arbitrary number of
<tt>&lt;smLink&gt;</tt> elements in the content model of
<tt>&lt;structLink&gt;</tt>
<li> Bug fix [OIS bug #157]: invalid use of <tt>OTHERTYPE</tt>,
<tt>OTHERMDTYPE</tt>, <tt>OTHERLOCTYPE</tt>, etc. attributes does <em>not</em>
cause the throwing of an exception, only the display of a warning message to
standard error; this is a violation of the informal METS semantics but not of
the METS schema (since this is not a condition that can be represented in
Schema)
<li> Bug fix [OIS bug #158] to deal with sequences of empty
<tt>&lt;Div&gt;</tt> siblings
<li> Bug fix [OIS bug #169] to deal with all element and attribute namespaces
properly
</ul>
</p>

<li> Version 1.3.1 (2004-05-04)
<p>
<ul>
<li> Ability to add additional namespace-qualified schema definitions to the
top-level <tt>&lt;mets&gt;</tt> element
<li> Added <tt>File.setCHECKSUMTYPE()</tt> method
<li> Removed requirement for <tt>ID</tt> attributes by <tt>&lt;MdSec&gt;</tt>
elements
<li> Ability to incorporate arbitrary XML (unvalidated, unsescaped) into a
METS file
<li> Change license terms to the GNU Lesser General Public License
</ul>
</p>

<li> Version 1.3.0 (2004-03-19)
<p>
<ul>
<li> Updated xlink href in Mets.java to match href in METS schema
<li> Bug fix [OIS bug #11] when reading empty xml tags in Any.java
<li> Added support for writing binary data with MetsWriter
<li> Added decode() method to Base64.java
<li> Conform to METS v1.3 (2003-05-05)
<ul>
<li> Add <tt>MODS</tt> value to <tt>MDTYPE</tt>
<li> Modify <tt>&lt;file&gt;</tt> attributes so that instead of just
<tt>CHECKSUM</tt> we have <tt>CHECKSUM</tt> and <tt>CHECKSUMTYPE</tt>, where
<tt>CHECKSUMTYPE</tt> is a controlled vocabulary as follows:
<tt>HAVAL</tt>, <tt>MD5</tt>, <tt>SHA-1</tt>, <tt>SHA-256</tt>,
<tt>SHA-384</tt>, <tt>SHA-512</tt>, <tt>TIGER</tt>, <tt>WHIRLPOOL</tt>
<li> Alter <tt>&lt;BehaviorSec&gt;</tt> to make it recursive, and add a new
behavior element to wrap mechanism and interfaceDef elements
</ul>
</ul>
</p>
</ul>
</p>

<table class="menu">
<tr>
<td class="inactive"><a class="menu" href="/web/20160429161508/http://hul.harvard.edu/mets/">Home</a></td>
<td class="active">News</td>
<td class="inactive"><a class="menu" href="doc">Documentation</a></td>
<td class="inactive"><a class="menu" href="download.html">Download</a></td>
<td class="spacing">&nbsp;</td>
</tr>
</table>

<p>
<address>
Copyright 2003-2006 by the President and Fellows of Harvard College<br>
Last updated 2006-07-03
</address>
</body>
</html>
<!--
     FILE ARCHIVED ON 16:15:08 Apr 29, 2016 AND RETRIEVED FROM THE
     INTERNET ARCHIVE ON 09:44:39 Oct 28, 2019.
     JAVASCRIPT APPENDED BY WAYBACK MACHINE, COPYRIGHT INTERNET ARCHIVE.

     ALL OTHER CONTENT MAY ALSO BE PROTECTED BY COPYRIGHT (17 U.S.C.
     SECTION 108(a)(3)).
-->