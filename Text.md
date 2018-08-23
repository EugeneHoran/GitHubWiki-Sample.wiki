# Text 

[Android][android]
## Table
  - [type](#type)
  - [text](#text)
  - [html](#html)
  - [text-align](#text-align)
  - [line-count](#line-count)
  - [font](#font)

## JSON Declarations 

### type 
- ```"type" : String``` - Set widget
- "type" : "text" 
```
{
  "content": [
    {
      "type": "text"
    }
  ]
}
```

### text
- ```"text" : String``` - Set display text (String format)
```
{
  "content": [
    {
      "type": "text",
      "text": "Hello World!"
    }
  ]
}
```


### html
- ```"html" : String``` - Set display text (HTML format)
```
{
  "content": [
    {
      "type": "text",
      "html": "<strong>Hello World!</strong>"
    }
  ]
}
```

### text-align
- ```"text-align" : String``` - Set horizontal gravity 
- Options **"text-align":**
  - **"left"**
  - **"center"**
  - **"right"**
```
{
  "content": [
    {
      "type": "text",
      "text-align": "center"
    }
  ]
}
```

### line-count
- ```"line-count" : int``` - Set max lines 
- Extra Options **"line-count":**
  - **"0"** = TODO
  - **"TODO"**
```
{
  "content": [
    {
      "type": "text",
      "line-count": 0
    }
  ]
}
```

### font
- ```"font" : Object``` - Set font settings
- **font** Object options
  - ```"size": int``` - Set text size
  - ```"family": String``` - Set font family
  - ```"weight": String``` - Set font family type
```
{
  "content": [
    {
      "type": "text",
      "font": {
        "size": 16,
        "family": "AvenirNext",
        "weight": "light"
      }
    }
  ]
}
```


	- font : Object 
				- size : Integer - Set text size
				- family : String - Font family
				- weight : String - Font family type

[android]: https://github.com/venuenext/venuenext_android/blob/8a961ed077fc6be15d82a060a2341b4cb61bb626/vncoreui/src/main/java/com/venuenext/vncoreui/ui/controls/widgets2/TextWidget2.java
