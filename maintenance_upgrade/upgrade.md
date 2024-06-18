## Upgrade


### Stop IIS application pools

![image](https://github.com/Septima/OneDoor/assets/1125134/fffafc68-1d9f-4f60-a7e1-f2e3f687cbdc)

![image](https://github.com/Septima/OneDoor/assets/1125134/36c18f3b-4341-46e4-a1ac-20ad71df08a3)

### Choose version 

Edit version @septima/onedoor-server in package.json

```json
{
  "type": "module",
  "dependencies": {
    "@septima/onedoor-server": "1.17.0"
  },
"scripts": {    
    "postinstall":"node postinstall"

  }
}
```
In a command prompt, navigate to install folder and execute command:

```
yarn 
```

Start above IIS application pools
Now, your site is running the selected version