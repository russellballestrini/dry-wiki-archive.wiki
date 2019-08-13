# Quick note before we start
The C++ provided here will work with any other file with minor adjustments, but for newcomers we'll be using this sample XML file:
```
<?xml version="1.0"?>
<zoo>
	<!-- Comments are implicly ignored -->
	<animal name="Alice" type="cat" domestic="true">
		<legs>4</legs>
		<favorite>Yarn Balls!</favorite>
	</animal>
	<animal name="Little Tim" type="elephant" domestic="false">
		<legs>4</legs>
		<favorite>Cold Water!</favorite>
	</animal>
	<animal name="Urho" type="warrior fish" domestic="false">
		<legs>0</legs>
		<favorite>My Axe!</favorite>
	</animal>
</zoo>
```
# Accessing XML Files In Your Game
You can load XML files just like any other resource via `ResourceCache` and interact with them as `XMLFile` and `XMLElement`. 
```
ResourceCache* cache = GetSubsystem<ResourceCache>();
XMLFile* Config = cache->GetResource<XMLFile>("Config/Sample.xml");
// Or you can do this if you want something quick
//Config->LoadFile("Config/Sample.xml");
```
# Reading XML Files
Reading them is a bit different from other libraries, where the API does not return a list of all elements that match a criteria, but you have to ask for the next element manually. Trust me, you'll get used to it (and even like it!).
```
// There is always one root in an XML document, so it's name is irrelevant
XMLElement XMLRoot = Config->GetRoot();
XMLElement XMLAnimal = XMLRoot.GetChild("animal");

while (XMLAnimal) {
	// GetAttribute() returns the raw string always
	String AnimalName = XMLAnimal.GetAttribute("name");
	String AnimalType = XMLAnimal.GetAttribute("type");
	// To convert to other types a Variant could be used
	Variant VarDomestic;
	IsDomestic.FromString(VariantType::VAR_BOOL, XMLAnimal.GetAttribute("domestic");
	Bool IsDomestic = VarDomestic.GetBool();
	
	String AnimalLegs = XMLAnimal.GetChild("legs").GetValue();
	String AnimalFavorite = XMLAnimal.GetChild("favorite").GetValue();

	String Greeting = IsDomestic ? "Hello!" : "Beware!";
	URHO3D_LOGINFO(Greeting + " My name is " + AnimalName + ". I am a " + AnimalType + " and have " + AnimalLegs + " legs. I like " + AnimalFavorite);
	// Important bit here!
	// If there isn't a sibling with same name, it returns null and execution then exits the loop
	XMLAnimal = XMLRoot.GetNext("animal");
};
```
