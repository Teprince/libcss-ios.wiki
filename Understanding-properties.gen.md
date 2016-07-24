Take "align_content" for example:*

~~~
	align_content:CSS_PROP_ALIGN_CONTENT 
    IDENT:( 
        INHERIT: 
        FLEX_START:0,ALIGN_CONTENT_FLEX_START 
        CENTER:0,ALIGN_CONTENT_CENTER 
        FLEX_END:0,ALIGN_CONTENT_FLEX_END  
        STRETCH:0,ALIGN_CONTENT_STRETCH 
        SPACE_BETWEEN:0,ALIGN_CONTENT_SPACE_BETWEEN
        SPACE_AROUND:0,ALIGN_CONTENT_SPACE_AROUND 
    IDENT:)
~~~

"align_content" is the property, which is used for the file/function name of the generated parser.

"CSS_PROP_OVERFLOW" is the css_properties_e enum value from
include/libcss/properties.h  Note enum value is the number of the
bytecode for the property.

Things in IDENT:( IDENT:) are rules to parser.

INHERIT: The property may be inherited.

FLEX_START:0,ALIGN_CONTENT_FLEX_START means if the value matches the FLEX_START string defined in parser/propstrings.{c|h}, then set the property to the enum value ALIGN_CONTENT_FLEX_START which is in src/bytecode/opcodes.h.  That opcodes enum is set up according to the bytecode design in docs/Bytecode. The 0 is for the flags, a part of the bytecode.  That's always 0.

Besides IDENT:, there are two another identifiers:(NUMBER & LENGTH_UNIT)

	flex_grow:CSS_PROP_FLEX_GROW 
	IDENT:INHERIT 
	NUMBER:( 
		true:FLEX_GROW_SET 
	NUMBER:)
	
	height:CSS_PROP_HEIGHT 
	IDENT:( 
		INHERIT: AUTO:0,HEIGHT_AUTO 
	IDENT:) 
	LENGTH_UNIT:( 
		UNIT_PX:HEIGHT_SET 
		DISALLOW:unit&UNIT_ANGLE||unit&UNIT_TIME||unit&UNIT_FREQ 
		RANGE:<0 
	LENGTH_UNIT:)