There's two parts to adding support for a property. Parse the property into bytecode(in src/parse/), and handle selection (in src/select/).

Take "align-content" for example:* 
***
1.  Add Property Emue in libcss/include/libcss/properties.h
