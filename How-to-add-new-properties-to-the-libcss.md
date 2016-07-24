There's two parts to adding support for a property. Parse the property into bytecode(in src/parse/), and handle selection (in src/select/).

Take "align-content" for example:* 
***
1.  Add Property enum in libcss/include/libcss/properties.h
    enum css_properties_e {
        /*somethig else*/
        CSS_PROP_ALIGN_CONTENT          = 0x073,
    }

    enum css_align_content_e {
        CSS_ALIGN_CONTENT_INHERIT     = CSS_ALIGN_TYPE_INHERIT,
        CSS_ALIGN_CONTENT_FLEX_START  = CSS_ALIGN_TYPE_FLEX_START,
        CSS_ALIGN_CONTENT_CENTER      = CSS_ALIGN_TYPE_CENTER,
        CSS_ALIGN_CONTENT_FLEX_END    = CSS_ALIGN_TYPE_FLEX_END,
        CSS_ALIGN_CONTENT_STRETCH     = CSS_ALIGN_TYPE_STRETCH,
        CSS_ALIGN_CONTENT_SPACE_BETWEEN = CSS_ALIGN_TYPE_SPACE_BETWEEN,
        CSS_ALIGN_CONTENT_SPACE_AROUND  = CSS_ALIGN_TYPE_SPACE_AROUND,
    };