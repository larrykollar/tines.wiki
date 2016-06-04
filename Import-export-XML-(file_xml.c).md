## Import/export XML (file_xml.c)

* import_xml &lt;filename>  
Imports an XML file below the current node.
* export_xml &lt;filename>  
Exports the current node, its siblings, and all sublevels to 'filename' as XML markup. 
Load an XML file with `import_xml` or `hnb -x file.xml` to see how it looks inside Tines.
* export_xml_branch &lt;filename>  
Exports the current entry and all sub-entries as XML.
* xml_cuddle (integer)  
If true, joins the data with nodes if there are no tags within the tag.