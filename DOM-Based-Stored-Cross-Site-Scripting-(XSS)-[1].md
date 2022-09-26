# DOM-Based Stored Cross-Site Scripting (XSS)[1]

Hey there!
First of all the badge is amazing 🎉

While reading the code with my Shielder (@ShielderSec) fellows we spotted a DOM-Based Stored Cross-Site Scripting (XSS) in the web server frontend code.

## Description
When a user enables the badge access point it will spawn a web server and serve a page showing and allowing to edit some configurations and the nearby devices.
The frontend code is implemented here: https://github.com/CyberSaiyanIT/rhc22-badge/tree/master/public

When browsing the root of the web server the `index.js`, `client.js`, and `helper.js` are loaded: https://github.com/CyberSaiyanIT/rhc22-badge/blob/master/public/index.html#L161-L165

The `index.js` is the entrypoint and, among the others, calls the [`setupRadar()`](https://github.com/CyberSaiyanIT/rhc22-badge/blob/master/public/js/index.js#L151-L176), which calls the [`query_radar`](https://github.com/CyberSaiyanIT/rhc22-badge/blob/master/public/js/client.js#L41-L47) function which asks the badge the list of the badges nearby, and finally `setupRadar()` will add the badges information through the [`append_table()`](https://github.com/CyberSaiyanIT/rhc22-badge/blob/master/public/js/helpers.js#L61-L70) function, which finally used the [`generate_table()`](https://github.com/CyberSaiyanIT/rhc22-badge/blob/master/public/js/helpers.js#L47-L59) to create the HTML table body.

Now that the call flow is *we hope* clear, let's focus on the vulnerable vulnerable function:
```javascript
  function generate_table(table, data, row_keys) {
    let tbody = table.createTBody();
    for (let element of data) {
      let row = tbody.insertRow();
      row_keys.forEach(key =>{
        let cell = row.insertCell();
        let text = document.createTextNode(element[key]);
        cell.appendChild(text);
	cell.setAttribute("data-column", labels[key]);
        cell.innerHTML = element[key];
      });
    }
  }
```

People used to JavaScript would already have noticed the *smelly* usage of `innerHTML`. Setting the `innerHTML` attribute of an HTML element will basically replace the actual HTML code parsed by the browser, meaning that if you control what's set, then you could add arbitrary client-side code and ... run arbitrary JavaScript code 🎉

As we mentioned - what reaches the `generate_table` function as `data` argument is the information of remote badges advertising themselves via Bluetooth Low Energy (BLE). This means that the input is remote controllable by an attacker advertising their own badge :) 

![telegram-cloud-photo-size-4-5866008084986576388-y](https://user-images.githubusercontent.com/1758689/191939906-948aad73-2378-40e4-a90c-77deaf0a7c0a.jpg)

## Limitations

The max allowed name of a badge (that's a firmware limitation) is 24 bytes, 3 of them (the first ones) which should be `[$num]` where `$num` should be a number from 1 to 7. 
Moreover, when a user connects to the badge through its AP, then they will have no internet connection. 

This means that:
- We can't relay on remote resources (i.e. `<script src=//15.rs>`)
- We are limited to payloads working when set via `innerHTML` (i.e. no `<script>` tags, no `<svg onload=code()>`, etc.)
- We are limited to a 21 chars payload (i.e. `<style/onload=alert()>` will not work because it's one char too long :-/)

The only payload we came up with is the following and requires a click/tap to trigger: `[4]<svg/onclick=alert()>`

## Exploit (the easy way)
1. Grab an Android phone
2. Install the [nrf Connect app](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp&hl=en&gl=US)
3. Rename your phone to `[4]<svg/onclick=alert()>`
4. In the app look for the packets of a real badge and clone it
5. Start advertising the cloned badge
6. Connect to a near-by badge via its AP
7. Open the web web server of the badge (http://192.168.4.1)
8. Browse the radar section
9. Notice a badge with an empty name but a large transparent square
10. Click / tap the big square
11. Notice the JavaScript pop-up (yes, it's the injected `alert()` being executed

## Exploit (the hard way)
1. Grab a Raspberry
2. Run the following commands as root:
```
hciconfig hci0 down
hciconfig hci0 up
hciconfig hci0 leadv 3
hciconfig hci0 noscan
hcitool -i hci0 cmd 0x08 0x0008 1d 02 01 02 19 09 5b 31 5d 3c 53 56 47 2f 6f  6e 63 6c 69 63 6b 3d 61 6c 65 72 74 28 29 3e
```
3. Connect to a near-by badge via its AP
4. Open the web web server of the badge (http://192.168.4.1)
5. Browse the radar section
6. Notice a badge with an empty name but a large transparent square
7. Click / tap the big square
8. Notice the JavaScript pop-up (yes, it's the injected `alert()` being executed

## Remediation
Replace `innerHTML` with `innerText`.

## Credits
Shielder (@ShielderSec)