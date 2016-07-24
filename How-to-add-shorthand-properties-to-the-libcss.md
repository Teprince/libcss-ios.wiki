Adding new shorthand properties to the parser is easy. Because the shorthand properties just set the values for other
properties, so they don't have their own bytecode.

Take "flex" for example:*

***  

1 Add property & keywords token
  
~~~
	enum in libcss/src/parse/propstrings.h
	enum {
		/* Properties */
		FIRST_PROP,
		/*something else*/
		FLEX,
		LAST_PROP = FLEX,
	}
	
	string in libcss/src/parse/propstrings.c
	const stringmap_entry stringmap[LAST_KNOWN] = {
		/*something else*/
		{ "flex", SLEN("flex") },
		/*something else*/
	}
~~~
  *Note: the order of emum & string must be the same*
  
 2 Add parse code
  
  * Add flex.c in libcss/src/parse/properties 
  
~~~
	css_error css__parse_flex(css_language *c,
	                          const parserutils_vector *vector, int *ctx,
	                          css_style *result)
	{
		//parse the data                
	}
~~~


 3 Add declaration statement in libcss/src/parse/properties/properties.h  

~~~
	css_error css__parse_flex(css_language *c,
        const parserutils_vector *vector, int *ctx,
        css_style *result);
~~~



  * Add property handler in libcss/src/parse/properties/properties.c

~~~
	const css_prop_handler property_handlers[LAST_PROP + 1 - FIRST_PROP] =
	{
		/*something else*/
		css__parse_flex,
		/*something else*/
	}
~~~
  *Note: the index of property handler must be equal to CSS_PROP_ALIGN_CONTENT*