# C# Coding Standard

## Class names and method names PASCAL CASE
-	MethodOne (Each word capitalised)

## Method arguments and local variables CAMEL CASE
-	localVariable (first word not capitalised)

## Don’t use indicate type in identifiers
-	string name; :white_check_mark:
-	string strName; :x:

## Don’t CAPSLOCK constants
-	ExampleConstant :white_check_mark:
-	EXAMPLECONSTANT :x:

## Meaningful names for variables, no random names

## Do not use abbreviations
-	exampleIdentifier :white_check_mark:
-	egIden :x:

## When using Pascal Case for a method or class that must have an abbreviation, abbreviations of 3 and over will capitalise only the first letter, 2 or less will capitalise all letters of the first word.
-	HtmlHelper____4 letters, 1 Capitalise
-	FtpTransfer____3 letters, 1 Capitalise
-	UIControl______2 letters, 2 Capitalise

## Do not use Underscores in identifiers
-	localVariable :white_check_mark:
-	local_Variable :x:


## Use
-	string :white_check_mark:
-	int :white_check_mark:
-	bool :white_check_mark:
## Do not use
-	String :x:
-	Int32 :x:
-	Boolean :x:

## Local variable declaration:
var stream = File.Create(path); :white_check_mark:
var customers = new Dictionary(); :white_check_mark:


## When Naming classes use a Noun or Noun Phrase

## Prefix interfaces with I
public interface IShape :white_check_mark:

## Name src files based on their main class, src name should match with the class name

## Ensure a clean clear structure for namespaces

## Align vertical curly brackets vertically

## Declare all variables at the top of the class, static variables first

## Use singular, one-word names for enums unless the enum has bit values.

## Do not specify the type of an enum unless it’s a bit field (int, long etc)

## do not specify the Enum type as an enum in the name
-	public enum Directions :white_check_mark:
-	public enum DirectionsEnum :x:

## do not use Flags as a suffix in enum names
-	[Flags]
public enum Directions :white_check_mark:
-	[Flags]
public enum DirectionsFlags :x:

## Use the suffix EventArgs when creating new classes with information on an event
public class BarcodeReadEventArgs : System.EventArgs :white_check_mark:


## Include the suffix EventHandler in the names of event handlers
public delegate void ReadBarcodeEventHandler(object sender, ReadBarcodeEventArgs e); :white_check_mark:


## Do not create parameters with the same name in different cases
private void MyFunction(string name, string Name) :x:

## Use the parameters sender and e in event handlers
public void ReadBarcodeEventHandler(object sender, ReadBarcodeEventArgs e) :white_check_mark:


## If a class needs an exception, include Exception as a suffix in the name
public class BarcodeReadException : System.Exception :white_check_mark:
