# build and debug V8 in OSX
## Preparation
follow https://github.com/v8/v8/wiki/Building-from-Source 

1. install git
2. install depot_tools   
http://commondatastorage.googleapis.com/chrome-infra-docs/flat/depot_tools/docs/html/depot_tools_tutorial.html
3. execute
```
gclient
fetch v8
cd v8
```

## Building and compiling
follow https://github.com/v8/v8/wiki/Building%20with%20GN

execute 
```
gn gen out.gn/foo --args='is_debug=true target_cpu="x64" v8_target_cpu="x64" v8_enable_gdbjit=true v8_enable_disassembler=true'

ninja -C out.gn/foo
```

## IDE
follow https://docs.google.com/document/d/1q3JkYNJhib3ni9QvNKIY_uarVxeVDiDi6teE5MbVIGQ

online browser
https://cs.chromium.org/chromium/src/v8/
