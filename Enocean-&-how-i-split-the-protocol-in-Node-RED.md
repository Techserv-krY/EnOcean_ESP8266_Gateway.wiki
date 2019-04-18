First of all, I'm not a trained Coder. Everything I present here I have taught myself through self-study and apply it to the best of my knowledge.

How does the whole thing look like in Node-RED
![Node-RED](https://github.com/Techserv-krY/EnOcean_ESP8266_Gateway/blob/master/Pictures/node-RED.PNG)

1. Connect to your ESP8266 gateway via TCP
2. We take the protocol out of each other.
For illustration we take a fake protocol

( 55 00 08 07 01 7A F6 30 5A 05 0F DB CF 00 01 FF FF FF FF 2D 00 24 )

```javascript
var start = msg.payload[0];
var data_length = (msg.payload[1] << 8) + msg.payload[2];

if (start === 0x55 && data_length > 0x0000) {
    var opt_length = msg.payload[3];
    var pack_type = msg.payload[4];
    var crc8h = msg.payload[5];
    var crc8h_buffer = msg.payload.slice(1, 5);
    var data = msg.payload.slice(6, (6 + data_length));
    var device = data.slice((data_length - 5), - 1);
    var device = Buffer.from(device ,"hex");
    var device = device.toString("hex");
    var opt_data = msg.payload.slice((6 + data_length), (6 + data_length + opt_length));
    var crc8d = msg.payload.slice((6 + data_length + opt_length), (6 + data_length + opt_length) + 1);
    var crc8d_buffer = msg.payload.slice(6, (6 + data_length + opt_length));
    
   
msg.payload = {start, data_length, opt_length, pack_type, crc8h, crc8h_buffer, data, device, opt_data, crc8d, crc8d_buffer};
}

return msg;
```
![](https://github.com/Techserv-krY/EnOcean_ESP8266_Gateway/blob/master/Pictures/output1.jpg)
![](https://github.com/Techserv-krY/EnOcean_ESP8266_Gateway/blob/master/Pictures/output2.jpg)
