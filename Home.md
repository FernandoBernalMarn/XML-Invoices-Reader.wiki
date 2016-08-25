#Welcome !!!

###On This section show all methods that contains this dll.

Into [Readme File](https://github.com/FernandoBernalMarn/XML-Invoices-Reader/blob/master/README.md) appears the structure of entities and the most basic methods to use this library.

## Installation

For the installation download the .dll via [NuGet](https://www.nuget.org/packages/XML-Invoices-Reader/).
_(This Wiki is based on the version 2.0.0)_
### Package Manager Console 

```
PM > Install-Package XML-Invoices-Reader
```

### NuGet Package Manager

```
Search "XML-Invoices-Reader"
```

## Usage

### Validate if local xml file contains a valid structure.

In this case exist a method that returns a bool indicating if the structure of string given is valid.

``` C#
using LectorFacturasXML;
using LectorFacturasXML.Entidades;
using System.IO;

string xmlString = File.ReadAllText(@"..\localPathXmlFile.xml");

if (TryParse.TryParseFromString(xmlString )) 
{
    var invoice = ...
}
```

### Validate if xml file loaded into string contains a valid structure.

In this case exist a method that returns a bool indicating if the structure of the local file given is valid.

``` C#
using LectorFacturasXML;
using LectorFacturasXML.Entidades;

if (TryParse.TryParseFromLocalFile(@"..\localPathXmlFile.xml")) 
{
    var invoice = ...
}
```

### Convert local xml file to Factura entity.

In this case the method GetData of the class FromLocalFile receives a string that contains local path where it is the xml file, this method not receive the file name, you get name of xml file given.

``` C#
using LectorFacturasXML;
using LectorFacturasXML.Entidades;

Factura invoiceLocalFile = FromLocalFile.GetData(@"..\localPathXmlFile.xml");

```

### Convert xml file loaded into string to Factura entity.

In this case the method GetData of the class FromString receives an string that contains all text of given xml file and a string that indicate the name given of the file into Factura.NombreArchivo.

``` C#
using LectorFacturasXML;
using LectorFacturasXML.Entidades;
using System.IO;

string xmlString = File.ReadAllText(@"..\localPathXmlFile.xml");
Factura invoiceString = FromString.GetData(xmlString, "FileName");

```

### Convert xml file loaded into XmlDocument to Factura entity.

In this case the method GetData of the class ReadXML receives an XmlDocument variable and string that indicate the name given of the file into Factura.NombreArchivo.

``` C#
using LectorFacturasXML;
using LectorFacturasXML.Entidades;
using System.Xml;

XmlDocument xmlDoc = new XmlDocument();
xmlDoc.Load(@"..\localPathXmlFile.xml");

Factura invoiceXmlDocument = ReadXML.GetData(xmlDoc, "FileName");

```

