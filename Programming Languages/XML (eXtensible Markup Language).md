

Elements - used for primary data (e.g. <`PolicyNumber>`, `<CustomerName>`)
Attributes - metadata or qualifiers (e.g. `status="Active"`, `type="Primary"`) 
	- All attribute values must be enclosed by quotation marks




# XSL (eXtensible Stylesheet Language)
A subset of XSL is XSL Transformations, which is also called XSLT. XSLT will be primary use for XSL(in duckcreek)

XSL is used to generate entirely different document from XML

hundreds of tools can do transformations examples are:
- Visual Studio
- XML Writer
- MSXSL.exe (Command line tool)
- TransXML.exe (in every Duck Creek Util folder)



Every XSL begins with a stylesheet declaration
often:
- define output method (if no output method specified output is xml)
- must contain at least one template element (`<xsl:template`), can have multiple


`match` attribute of `xsl:template` uses XPath expression to determine where processing begins in the source XML document
i.e. `match="/"`  would start the "context" at the root <- impacts other stuff like `xsl:value-of select`


`xsl: value-of` statement retrieves data from XML using another XPath expression
i.e. `<xsl:value-of select="root/Name"/>`  
(locates `Name` element inside the `root` element and outputs value)
(outputs: Hello Jim!)

``` XML
<root>
	<Name>Jim</Name>
</root>
```

``` XSL
<xsl:stylesheet version="1.0"
xmlns:xsl="http://www.w3.org/1999/xsl/Transform">

<xsl:output method="text"
index="yes"
omit-xml-declaration="yes"/>


<xsl:template match= "/">
Hello <xsl:value-of select = "root/Name"/>!
</xsl:template>

</xsl:stylesheet>
```

additional Xpath examples
- /Name - Starts with a Name element directly under the root
- //Name - Selects all descendant elements named Name


`<xsl:value-of select="books/@bookshelf"/>`
gives the attribute of bookshelf  in element books
i.e. `<books count="3" bookshelf="Light Reading">`

`<xsl:value-of select="data/books/book[3]/>` gets the 3rd book of books element
`books[3]` = 3rd book -> NOT 0-indexed
if u put an non-existent index it outputs nothing, no return value & output will look blank

2 commonly used functions are 
`position()`
-> identifies current position of an element within a sequence 
`[position(3)]` = `[3]`

`last()`
-> always refers to the final element in a sequence 
`books/book[last()]` -> gets the last book 

can use logic ie `position()!=last()`







`xsl:copy-of` creates an exact copy of XML content at the location specfiied by its attribute preserves full struction of the selected node and everything contained within it
i.e.
``` XML
<root>
	<emotions>
		<emotion>excited</emotion>
		<emotion>happy</emotion>
		<emotion>sad</emotion>
	</emotions>
</root>
```

``` XSL
<xsl:stylesheet version="1.0"
xmlns:xsl="http://www.w3.org/1999/XSL/Transform">

<xsl:output method="xml"
index="yes"
omit-xml-declaration="yes />

<xsl:template match="/">
	<xsl:copy-of select="root/emotions"/>
</xsl:template>

</xsml:stylesheet>
```


template begins at root node `match:"/"`
`xsl:copy-of statement specifies different starting point for copied content"`
XPath expression selects only the `<emotions>` element and everything it contains
output:
``` XML 
<root>
	<emotions>
		<emotion>excited</emotion>
		<emotion>happy</emotion>
		<emotion>sad</emotion>
	</emotions>
</root>
```

copy one: `<xsl:copy-of="root/emotions/emotion[2]"/>` copies `<emotion>happy</emotion>`
copy descendants: `<xsl:copy-of select="//emotion"/>` copies all emotion elements



`xsl:for-each` used to loop through matching nodes and process each one individually
``` XSL
<xsl:for-each select="books/book">
	<xsl:value-of select="title"/>
	<xsl:text>&#010;</xsl:text/>
</xsl:for-each>
```


`<xsl:text> </xsl:text>` to display text 
`<xsl:text>&#010;</xsl:text>` the `&#010` represents line break 

``` XML
<books>
	<book>
		<title> Debugging </title>
		<subtitle> The 9 indispensible rules for finding even... </subtitle>
		<author>David J. Agans</author>
		<publish>AMACOM</publish>
		<prices>
			<price currency="USD"> 21.95</price>
		</prices>
	</book>
	<book>
		......
	</book>
	
	...
</books>

```

``` XSL
<xsl:stylesheet version="1.0" xmlns:xsl="http///w3.org/1999/XSL/Transform">
<xsl:output method="text" indent="yes" omit-xml-declaration="yes"/>

<xsl:template match="/">
	<xsl:text> Books with subtitles:&#010;</xsl:text>
	<xsl:for-each select="book/book[subtitle]">
		<xsl:value-of select="title"/> <xsl:text>&#010;</xsl:text>
	</xsl:for-each>
</xsl:template>
</xsl:stylesheet>
```
-> write the title of each `<book>` in `<books>`, only include `<book>` that has `<subtitle>` element



`not()` -> ie `books/book[not(subtitle)]`

can also do 
`books/book[subtitle="]` which checks for books w/ empty `<subtitle>` element

`[]` = apply a filter, predicate (t/f)
ie
`books/book[prices/price[@currency='GBP']]`
return `<book>` that has prices and has GBP price
vs 
`books/book/prices/price@currency='GBP'`
return true/false GBP is in the books path

`&lt` = <
`&gt` = >

`xsl:if` for conditional logic to see if item exists or condition is true
`<xsl:if test=>` -> tests the if and continues if its true
```XML
<items>
	<Item price="10.00" description="A wonderful item" retailValue="15.00"/>
</items>
```
``` XSL
	<xsl:if test ="@price &lt; @retailValue>
		<Discountitem>
			<xsl:value-of select="@description"/>
		</Discountitem>
	</xsl:if>
```
if price attribute is < retailValue attribute then write
``` xml
<Discountitem> ___@description___</Discountitem>
```



`xsl:choose` similar to "if/else if/else" statement 
inside `<xsl:when>` are the ifs/ else ifs, so first match = other conditions skipped

``` XSL
<xsl:choose>

<xsl:when test="//price &gt; 50>
	<xsl:text>One/+ of items has price greater than 50</xsl:text>
</xsl:when>

<xsl:when ....>
...
</xsl:when>

<xsl:otherwise>
	<xsl:text>None of 'when' statements were true</xsl:text?
</xsl:otherwise>

</xsl:choose>
```