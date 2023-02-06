

# wax.html - HTML handling


###### wax.html.encode
- **`wax.html.encode( text: string) : string`**


Encode html special symbols found in text to html entities

```lua
  	local decoded = [[ 1>0 & 'a'<"b" ]]
  	local encoded = [[ 1&gt;0 &amp; &apos;a&apos;&lt;&quot;b&quot; ]]

  	assert(html.encode(decoded) == encoded)
```


###### wax.html.decode
- **`wax.html.decode( html: string) : string`**


Decode html special symbols found in text to plain representation

```lua
  	local decoded = [[ 1>0 & 'a'<"b" ]]
  	local encoded = [[ 1&gt;0 &amp; &apos;a&apos;&lt;&quot;b&quot; ]]

  	assert(html.decode(encoded) == decoded)
```
