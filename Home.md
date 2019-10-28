<h1>METS Java Toolkit, Version 1.5</h1>

<table class="menu">
<tr>
<td class="active">Home</td>
<td class="inactive"><a class="menu" href="news.html">News</a></td>
<td class="inactive"><a class="menu" href="doc">Documentation</a></td>
<td class="inactive"><a class="menu" href="download.html">Download</a></td>
<td class="spacing">&nbsp;</td>
</tr>
</table>

<p>
We present a Java toolkit for the procedural construction, validation,
and marshalling and unmarshalling for METS.  <a href="https://web.archive.org/web/20170206093509/http://www.loc.gov/standards/mets">METS</a>, the Metadata
Encoding &amp; Transmission Standard, is intended to provide a
standardized <a href="https://web.archive.org/web/20170206093509/http://www.w3.org/XML/">XML</a> encoding for
transmission of complex digital library objects between systems.
While it provides standard containers and encoding mechanisms for
descriptive and administrative metadata, it does <em>not</em> define
the content or format of that metadata.  However, the content and
format of structural metadata is explicitly mandated within the METS
specification.
<p>

<p>
The METS schema is expressed using the <a href="https://web.archive.org/web/20170206093509/http://www.w3.org/">W3C</a> <a href="https://web.archive.org/web/20170206093509/http://www.w3.org/XML/Schema">XML Schema</a> definition
language.  The standard is maintained in the <a href="https://web.archive.org/web/20170206093509/http://lcweb.loc.gov/marc/ndmso.html">Network Development and
MARC Standards Office</a> of the <a href="https://web.archive.org/web/20170206093509/http://www.loc.gov/">Library
of Congress</a>, and is being developed as an initiative of the <a href="https://web.archive.org/web/20170206093509/http://www.clir.org/diglib/">Digital Library Federation</a>.
</p>

</p>
METS incorporates by reference a subset of the XML <a href="https://web.archive.org/web/20170206093509/http://www.w3.org/TR/2001/REC-xlink-20010627/">XLink</a> <a href="https://web.archive.org/web/20170206093509/http://www.loc.gov/standards.mets/xlink.xsd">schema</a> for
defining simple relationships between METS files and external
entities.
</p>

<p>
The current toolkit supports Mets Version 1.5 (April 12, 2005).
</p>

<a class="name" name="architecture">
<h2>1 Architecture</h2>

<p>
The toolkit is a Java binding framework in which each element of a METS
file is represented in memory by an instantiated object.
Thus, the root <tt>&lt;mets&gt;</tt> element is represented by a
<tt>Mets</tt> object,
the <tt>&lt;metsHdr&gt;</tt> element by a <tt>MetsHdrs</tt> object,
and so on.
</p>

<p>
Note that the class design, and
the  invocation signatures of some of the toolkit API
class methods have changed in an incompatable manner from an
<a href="/web/20170206093509/http://hul.harvard.edu/mets-1.1">earlier version</a> of the toolkit.
</p>

<a class="name" name="validation">
<h2>2 Validation</h2>

<p>
The toolkit supports both local and global validation of METS files:
</p>

<p>
<ol>
<li> Local
<ol type="a">
<li> Required attributes
<li> Required content model elements
</ol>
<li> Global
<ol type="a">
<li> ID/IDREF consistency: all IDREFs reference a defined ID
</ol>
</ol>
</p>

<p>
Validation is performed by invoking the <tt>validate()</tt> method on an
instantiated <tt>Mets</tt> objects:
<blockquote>
<pre>
mets.validate (new MetsValidator ());
</pre>
</blockquote>
</p>

<p>
The <tt>MetsValidator</tt> object maintains pertinent state information across
the local validation of each element of the METS file to allow global
validation. 
</p>

<a class="name" name="serialization">
<h2>3 Serialization/De-serialization</h2>

<p>
Serialization and de-serialization are performed by invoking the
<tt>write()</tt> and <tt>read()</tt> methods of a <tt>Mets</tt> object:
<blockquote>
<pre>
mets.write (new MetsWriter (<em>InputStream</em>));
mets.read (new MetsReader (<em>OutputStream</em>));
</pre>
</blockquote>
</p>

<a class="name" name="examples">
<h2>4 Examples</h2>

<p>
The following example procedurally creates a new METS file.
The general principle is to instantiate an object corresponding to a
particular METS schema element, set its various attributes, and
then add it to the content model of its parent:
<blockquote>
<pre>
Mets mets = new Mets ();
mets.setOBJID ("123456");
mets.setLABEL ("My title");
mets.setTYPE  ("myType");
mets.setPROFILE ("myProfile");
  MetsHdr metsHdr = new MetsHdr ();
    Agent agent = new Agent ();
    agent.setRole (Role.CREATOR);
      Name name = new Name ();
      name.getContent ().add (new PCData ("C. Reator"));
    agent.getContent ().add (name);
  metsHdr.getContent ().add (agent);
  ...
mets.getContent ().add (metsHdr);
...

mets.validate (new MetsValidator ());

FileOutputStream out = new FileOutputStream ("mets.xml");
mets.writer (new MetsWriter (out));
out.close ();
</pre>
</blockquote>
</p>
<p>
The following example de-serializes an existing METS file into an
validated in-memory representation:
<blockquote>
<pre>
FileInputStream in = new FileInputStream ("mets.xml");
Mets mets = Mets.reader (new MetsReader (in));
in.close ();

mets.validate (new MetsValidator ());
</pre>
</blockquote>
</p>

<a class="name" name="distribution">
<h2>5 Distribution Package</h2>

<p>
The toolkit is organized into three packages:
<blockquote>
<pre>
edu.harvard.hul.ois.mets
edu.harvard.hul.ois.mets.helper
edu.harvard.hul.ois.mets.helper.parser
</pre>
</blockquote>
The top-level package, <tt>edu.harvard.hul.ois.mets</tt>, contains the
METS element binding classes, e.g.,
<tt>Mets</tt> for <tt>&lt;mets&gt;</tt>,
<tt>MetsHeader</tt> for <tt>&lt;metsHdr&gt;</tt>, etc.
The helper package, <tt>edu.harvard.hul.ois.mets.helper</tt>, contains
various utility classes necessary for serializing (<tt>MetsWriter</tt>),
de-serializing (<tt>MetsReader</tt>), and validation
(<tt>Validator</tt>).
The parser package, <tt>edu.harvard.hul.ois.mets.helper.parser</tt>,
contains the low-level XML parser (<tt>Parser</tt>) and its supporting
classes.
</p>

<p>
This version of the METS toolkit (Version 1.3.4, 2005-03-04)
is made available under the terms of the GNU Lesser General Public
License (LGPL) on the <a href="download.html">download page</a>.
</p>

<p>
The distribution directory is organized as follows:
<blockquote>
<pre>
mets/
     COPYING                          # GNU Lesser General Public License
     LICENSE                          # METS Java Toolkit license information
     Makefile
     README                           # This file
     RELEASE                          # Release notes
     bin/                             # METS toolkit Jar file
              mets.jar
     classes/                         # Source and class file tree
              edu/harvard/hul/ois/mets/
                                       Makefile
                                       *.java
                                       helper/
                                              Makefile
                                              *.java
                                              parser/
                                                     Makefile
                                                     *.java
     doc/                             # Javadoc
              *.html
     examples/                        # Examples
              README
              Makefile
              Copy.java
              Write.java
     lib/ ...                         # This directory tree is empty
     src/ ...                         # This directory tree is empty
</pre>
</blockquote>
All three packages are aggregated into a single JAR file, <tt>mets.jar</tt>.
</p><p>
<strong>Note</strong>: The empty <tt>lib/</tt> and <tt>src/</tt> directory
trees are present to conform to standard Harvard University Library
development guidelines.
</p>

<a name="documentation">
<h2>6 Toolkit API Documentation</h2>

<p>
Documentation for the METS toolkit API is
<a href="doc">available</a>.
</p>

<a class="name" name="todo">
<h2>7 To Do</h2>

<p>
<ol>
<li> Sequence order validation
<li> Support arbitrary entity references (toolkit supports character
references (decimal and hexadecimal) and the standard named entites:
<tt>&amp;amp;</tt>, <tt>&amp;apos;</tt>, <tt>&amp;gt;</tt>, <tt>&amp;lt;</tt>,
and <tt>&amp;quot;</tt>)
<li> ID/IDREF references to non-METS schema elements, e.g. DMDID reference to
MODS element
</ol>
</p>

<table class="menu">
<tr>
<td class="active">Home</td>
<td class="inactive"><a class="menu" href="news.html">News</a></td>
<td class="inactive"><a class="menu" href="doc">Documentation</a></td>
<td class="inactive"><a class="menu" href="download.html">Download</a></td>
<td class="spacing">&nbsp;</td>
</tr>
</table>

<p>
<address>
Copyright 2003-2007 by the President and Fellows of Harvard College<br>
Last updated 2007-07-16
</address>
</body>
</html>
<!--
     FILE ARCHIVED ON 09:35:09 Feb 06, 2017 AND RETRIEVED FROM THE
     INTERNET ARCHIVE ON 09:41:01 Oct 28, 2019.
     JAVASCRIPT APPENDED BY WAYBACK MACHINE, COPYRIGHT INTERNET ARCHIVE.

     ALL OTHER CONTENT MAY ALSO BE PROTECTED BY COPYRIGHT (17 U.S.C.
     SECTION 108(a)(3)).
-->
<!--
playback timings (ms):
  LoadShardBlock: 479.182 (3)
  exclusion.robots: 0.908
  captures_list: 528.097
  load_resource: 344.66 (2)
  exclusion.robots.policy: 0.878
  PetaboxLoader3.resolve: 230.53 (2)
  CDXLines.iter: 19.967 (3)
  PetaboxLoader3.datanode: 486.609 (5)
  esindex: 0.019
  RedisCDXSource: 3.759
-->