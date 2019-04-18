First of all, I'm not a trained Coder. Everything I present here I have taught myself through self-study and apply it to the best of my knowledge.

How does the whole thing look like in Node-RED
![Node-RED](https://github.com/Techserv-krY/EnOcean_ESP8266_Gateway/blob/master/Pictures/node-RED.PNG)

1. Connect to your ESP8266 gateway via TCP
2. We take the protocol out of each other.
For illustration we take a fake protocol
( 55 FF FF 07 01 7A F6 30 FF A1 AE 18 30 03 FF FF FF FF FF 00 24 )

```javascript
var start = msg.payload[0];
var data_length = (msg.payload[1] << 8) + msg.payload[2]; // you can use both version for data_length
var data_length1 = 256 * msg.payload[1] + msg.payload[2]; // you can use both version for data_length

if (start === 0x55 && data_length > 0x0000) {
    var opt_length = msg.payload[3];
    var pack_type = msg.payload[4];
    var crc8h = msg.payload[5];
    var crc8h_buffer = msg.payload.slice(1, 5);
    var data = msg.payload.slice(6, (6 + data_length));
    var y = data[2].toString(16);
    var x = parseInt(y, 16).toString(2);
    var x = x.slice(0,-4);

msg.payload = {start, data_length, data_length1, data_calc, num, opt_length, pack_type, crc8h, crc8h_buffer, data};
}

return msg;
```
![](https://github.com/Techserv-krY/EnOcean_ESP8266_Gateway/blob/master/Pictures/output1.jpg)