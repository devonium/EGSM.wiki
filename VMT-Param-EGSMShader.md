
```
// Material will use "ShaderName" only when EGSM is installed
UnlitGeneric
{
    "EGSMShader" "ShaderName"
}    
```

```
// Will only use params defined inside "EGSMShader" { ... }
UnlitGeneric
{
    "EGSMShader"
    {
        "Shader" "ShaderName"
        "$basetexture" "hunter/myplastic"
    }
}   
```
No EGSM
---
![](https://i.imgur.com/hRFLuGQ.png)  
EGSM installed
---
![](https://i.imgur.com/BYhWke1.png)
![](https://i.imgur.com/5LxtNzD.png)