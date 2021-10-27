### How to edit
- Goto your workspace folder.
- Find `fates-admin`.
- Inside `fates-admin` there will be a file called UI.json
> If you don't have UI.json in `fates-admin` you need to execute fates admin for it to download.

It should look like this
```json
{"CommandBar":{"Arrow":{"Color":{"R":255,"G":255,"B":255}},"InputText":{"Color":{"R":255,"G":255,"B":255}},"Background":{"Transparency":0.25,"Color":{"R":32,"G":33,"B":36}}},"CommandList":{"Background":{"Transparency":0.25,"Color":{"R":32,"G":33,"B":36}},"Title":{"Text":"Search Commands","Color":{"R":184,"G":187,"B":195}}},"Notification":{"Background":{"Transparency":0.25,"Color":{"R":32,"G":33,"B":36}},"Title":{"Text":"Notification","Color":{"R":220,"G":224,"B":234}},"Message":{"Color":{"R":220,"G":224,"B":234}}},"Command":{"Background":{"Transparency":0.75,"Color":{"R":32,"G":33,"B":36}},"TextColor":{"R":220,"G":224,"B":234}}}
```
If you want to make it easier to edit use https://jsonformatter.org/

### FAQ

* What does `RGB` mean?
> If you use a [color picker](https://www.google.com/search?hl=en&q=rgb%20color%20picker) and `RGB` is `115, 104, 73` then in config.json it would be
```
R = 115
G = 104
B = 73
```

* JSON Errors
> All JSON errors are reported in the developer console.

* Can we share our themes?
> We have a channel in our [discord server](https://discord.gg/uFPpTSnDCp) to allow users to share themes.