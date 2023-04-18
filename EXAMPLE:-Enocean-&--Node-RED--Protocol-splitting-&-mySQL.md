First of all, I'm not a trained Coder. Everything I present here I have taught myself through self-study and apply it to the best of my knowledge.

How does the whole thing look like in Node-RED
![Node-RED](https://github.com/Techserv-krY/EnOcean_ESP8266_Gateway/blob/master/Pictures/node-RED.PNG)

A short example of the first function block after tcp.
1. Connect to your ESP8266 gateway via TCP
2. We take the protocol out of each other.
For illustration we take a fake protocol

( 55 00 08 07 01 3D F6 90 5A 05 0F DB CF 00 01 FF FF FF FF 2D 00 6B )

```javascript
// Funktion zum Extrahieren von Nachrichten aus Rohdaten mit Hilfe von Rekursion
function extractMessages(data, currentIndex, messages) {
    // Wenn der aktuelle Index größer oder gleich der Datenlänge ist, geben die Nachrichten zurück
    if (currentIndex >= data.length) {
        return messages;
    }

    // Suche den Start der Nachricht
    const messageStart = data.findIndex((byte, index) => byte === 0x55 && index >= currentIndex);
    // Wenn keine Nachricht gefunden wurde, gib die Nachrichten zurück
    if (messageStart === -1) {
        return messages;
    }

    // Suche den Start der nächsten Nachricht
    const nextMessageStart = data.findIndex((byte, index) => byte === 0x55 && index > messageStart);
    // Wenn keine nächste Nachricht gefunden wurde, setze das Nachrichtenende auf die Datenlänge
    const messageEnd = nextMessageStart === -1 ? data.length : nextMessageStart;
    // Extrahiere die Nachricht
    const message = data.slice(messageStart, messageEnd);

    // Rufe die Funktion rekursiv auf, um weitere Nachrichten zu extrahieren
    return extractMessages(data, messageEnd, [...messages, message]);
}

// CRC-8 Funktion zur Berechnung der Prüfsumme
function crc8(data) {
    const POLYNOM = 0x07;
    let crc = 0;

    // Berechne die CRC-8 Prüfsumme
    for (const byte of data) {
        crc ^= byte;
        for (let i = 0; i < 8; i++) {
            const carry = crc & 0x80;
            crc = (crc << 1) & 0xFF;
            if (carry) {
                crc ^= POLYNOM;
            }
        }
    }

    return crc;
}

// Funktion zum Parsen eines EnOcean-Telegramms
function parseEnOceanTelegram(telegram) {
    // Extrahiere die relevanten Teile des Telegramms
    const syncByte = telegram[0];
    const dataLength = (telegram[1] << 8) | telegram[2];
    const optionalLength = telegram[3];
    const packetType = telegram[4];
    const crc8Header = telegram[5];
    const data = telegram.slice(6, 6 + dataLength);
    const optionalData = telegram.slice(6 + dataLength, 6 + dataLength + optionalLength);
    const crc8Data = telegram[telegram.length - 1];

    // Berechne die CRC-8 Prüfsumme für den Header und die Daten
    const header = telegram.slice(1, 5);
    const calculatedCrc8Header = crc8(header);
    const headerCrcOk = calculatedCrc8Header === crc8Header;

    const calculatedCrc8Data = crc8([...data, ...optionalData]);
    const dataCrcOk = calculatedCrc8Data === crc8Data;

    // Gib das geparste Telegramm und den CRC-Status zurück
    return {
        syncByte,
        dataLength,
        optionalLength,
        packetType,
        crc8Header,
        data,
        optionalData,
        crc8Data,
        headerCrcOk,
        dataCrcOk,
    };
}

// Funktion zum Senden des geparsten Telegramms
function send_out(parsedTelegram, ID) {
    const { syncByte, dataLength, optionalLength, packetType, crc8Header, data, optionalData, crc8Data, headerCrcOk, dataCrcOk } = parsedTelegram;
    let newMsg = { ID: ID };
    newMsg.payload = {
        syncByte,
        dataLength,
        optionalLength,
        packetType,
        crc8Header,
        data,
        optionalData,
        crc8Data,
        headerCrcOk,
        dataCrcOk
    };

    // Überprüfe, ob ein neuer Shield gefunden wurde. Wenn ja, füge ihn in SQL ein, sonst wähle aus
    if (data[0] === 0x00 && data[1] === 0xff) {
        let device = Buffer.from(data.slice(1), "hex").toString("hex");
        newMsg.topic = "INSERT IGNORE INTO `node_eno_shields` (`created`, `modified`, `shield`) VALUES ( now(), now(), '" + device + "'); select * from `node_eno_shields` where shield = '" + device + "'";
        newMsg.telegram = { "DeviceID": device, "Data": data, "OptData": optionalData };
    } else { // Wenn ein neues Gerät gefunden wurde, füge es in SQL ein, sonst wähle aus
        let deviceBytes = data.slice((dataLength - 5), -1);
        let device = Buffer.from(deviceBytes, "hex").toString("hex");
        if (deviceBytes[0] !== 0xff && device.length !== 0) { // Länge = Überprüfung für Antwort-Telegramm - wir brauchen sie nicht
            newMsg.topic = "INSERT IGNORE INTO `node_eno_devices` (`created`, `modified`, `deviceid`) VALUES ( now(), now(), '" + device + "'); SELECT `node_eno_devices`.* , `node_eno_shields`.`build`, `node_eno_shields`.`floor`, `node_eno_shields`.`room`, `node_eno_shields`.`ip` FROM `node_eno_devices` INNER JOIN `node_eno_shields` ON `node_eno_devices`.`shield` = `node_eno_shields`.`shield` WHERE `deviceid` = '" + device + "'";
            newMsg.telegram = { "DeviceID": device, "Data": data, "OptData": optionalData };
        } else {
            if (device.length === 0) { // Für Debug-Antwort
                node.warn("Debug Response");
                node.error(parsedTelegram);
                return;
            } else {
                return;
            }
        }
    }
    node.send(newMsg, false);
    return;
}

// Ersetze rawData durch die tatsächlichen Eingangsdaten in deinem Node-RED-Flow
const rawData = msg.payload;

// Extrahiere die Nachrichten aus den Rohdaten
const messages = extractMessages(rawData, 0, []);

// Verarbeite und sende jede Nachricht separat mit der ursprünglichen msg.id
messages.forEach(message => {
    const parsedTelegram = parseEnOceanTelegram(message);

    if (!parsedTelegram.headerCrcOk || !parsedTelegram.dataCrcOk) {
        const crcErrors = [];
        if (!parsedTelegram.headerCrcOk) crcErrors.push("header");
        if (!parsedTelegram.dataCrcOk) crcErrors.push("data");
        const errorMessage = `Wrong CRC for ${crcErrors.join(" and ")} in telegram: ${JSON.stringify(message)}`;
        node.error(errorMessage);
    } else {
        // Rufe die send_out-Funktion mit dem geparsten Telegram auf
        send_out(parsedTelegram, msg.ID);
    }
});
return;
```
![](https://github.com/Techserv-krY/EnOcean_ESP8266_Gateway/blob/master/Pictures/output1.jpg)
![](https://github.com/Techserv-krY/EnOcean_ESP8266_Gateway/blob/master/Pictures/output2.jpg)

![](https://github.com/Techserv-krY/EnOcean_ESP8266_Gateway/blob/master/Pictures/EnO_protocol.jpg)

Download [EnOceanSerialProtocol3.pdf](https://www.enocean.com/fileadmin/redaktion/pdf/tec_docs/EnOceanSerialProtocol3.pdf)

An excerpt and example of my database i use in Node RED

```
--
-- Database: `node_techserv`
--

-- --------------------------------------------------------

--
-- Table structure for table `node_eno_devices`
--

CREATE TABLE `node_eno_devices` (
  `created` datetime NOT NULL,
  `modified` datetime NOT NULL,
  `shield` varchar(8) NOT NULL,
  `baseid` decimal(3,0) NOT NULL,
  `deviceid` varchar(8) NOT NULL,
  `eep` varchar(8) NOT NULL,
  `name` varchar(30) DEFAULT NULL,
  `wert1` varchar(8) DEFAULT NULL,
  `wert2` varchar(8) DEFAULT NULL,
  `wert3` varchar(8) DEFAULT NULL,
  `wert4` varchar(8) DEFAULT NULL,
  `gruppe1` varchar(30) DEFAULT NULL,
  `gruppe2` varchar(30) DEFAULT NULL,
  `gruppe3` varchar(30) DEFAULT NULL,
  `gruppe4` varchar(30) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

--
-- Dumping data for table `node_eno_devices`
--

INSERT INTO `node_eno_devices` (`created`, `modified`, `shield`, `baseid`, `deviceid`, `eep`, `name`, `wert1`, `wert2`, `wert3`, `wert4`, `gruppe1`, `gruppe2`, `gruppe3`, `gruppe4`) VALUES
('2018-12-17 09:03:30', '2018-12-17 09:03:30', 'ffd77200', '0', '019ba9f2', 'a5-02-05', 'Temperatur', NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL),
('2018-12-22 11:09:35', '2018-12-22 11:09:35', 'ffd77200', '0', '01a88ebc', 'a5-13-0x', 'Wetterstation', NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL),
('2018-12-25 05:39:12', '2018-12-25 05:39:12', 'ffd77200', '2', '0500e514', 'a5-3f-7f', 'Jalousie1', '55', '55', '3.2', '3.2', 'Storen', NULL, NULL, NULL),
('2018-12-19 19:12:21', '2018-12-19 19:12:21', 'ffd77200', '1', '0500e8c1', 'a5-3f-7f', 'Jalousie2', '55', '55', '3.2', '3.2', 'Storen', NULL, NULL, NULL),
('2018-12-25 05:50:35', '2018-12-25 05:50:35', 'ffd77200', '3', '0500fe6e', 'a5-3f-7f', 'Jalousie3', '55', '55', '3.2', '3.2', 'Storen', NULL, NULL, NULL),
('2018-12-25 06:59:46', '2018-12-25 06:59:46', 'ffd77200', '4', '0500fece', 'a5-3f-7f', 'Jalousie4', '55', '55', '3.2', '3.2', 'Storen', NULL, NULL, NULL),
('2018-12-25 07:01:01', '2018-12-25 07:01:01', 'ffd77200', '6', '05033ad5', 'a5-3f-7f', 'Markiese', '70', '70', NULL, NULL, 'Markiese', NULL, NULL, NULL),
('2018-12-19 19:11:58', '2018-12-19 19:11:58', 'ffd77200', '5', '05033b13', 'a5-3f-7f', 'Jalousie5', '57', '55', '3.2', '3.2', 'Storen', NULL, NULL, NULL),
('2019-01-01 00:00:00', '2019-01-01 00:00:00', 'XX', '0', 'XX', 'XX', NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL);

-- --------------------------------------------------------

--
-- Table structure for table `node_eno_eep`
--

CREATE TABLE `node_eno_eep` (
  `func` varchar(30) NOT NULL,
  `manu` varchar(30) NOT NULL,
  `bez` varchar(30) NOT NULL,
  `eep` varchar(8) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

--
-- Dumping data for table `node_eno_eep`
--

INSERT INTO `node_eno_eep` (`func`, `manu`, `bez`, `eep`) VALUES
('Temperatursensor', 'EnOcean', 'STM330', 'a5-02-05'),
('Bewegungsmelder', 'Eltako', 'FBH65TFB - Temp/Hum', 'a5-04-x2'),
('Bewegungsmelder', 'Flextron', 'Sensolux', 'a5-08-01'),
('Bewegungsmelder', 'Eltako', 'FBH65TFB - Lux/Motion', 'a5-08-0x'),
('Wetterstation', 'Eltako', 'FWS61-24V', 'a5-13-0x'),
('Licht', 'MeanWell', 'LCM-60EO', 'a5-38-08'),
('Jalousie', 'Eltako', 'FSB61NP-230V', 'a5-3f-7f'),
('Schalter', 'Diverse', 'Diverse', 'f6-02-01'),
('Bewegungsmelder', 'Eltako', 'FBH65TFB - Motion', 'f6-02-0x'),
('XX', 'XX', 'XX', 'XX');

-- --------------------------------------------------------

--
-- Table structure for table `node_eno_room`
--

CREATE TABLE `node_eno_room` (
  `id` int(11) NOT NULL,
  `build` varchar(2) NOT NULL,
  `floor` varchar(3) NOT NULL,
  `room` varchar(20) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

--
-- Dumping data for table `node_eno_room`
--

INSERT INTO `node_eno_room` (`id`, `build`, `floor`, `room`) VALUES
(1, 'XX', 'XX', 'XX'),
(2, 'A', 'EG', 'Wintergarten'),
(3, 'A', 'EG', 'Wohnzimmer'),
(4, 'A', 'EG', 'Kuche'),
(5, 'A', 'EG', 'WC'),
(6, 'A', 'EG', 'Gang_WC'),
(7, 'A', 'EG', 'Vorhaus'),
(8, 'A', 'EG', 'Gang'),
(9, 'A', '1OG', 'Elternzimmer'),
(10, 'A', '1OG', 'Gang'),
(11, 'A', '1OG', 'Bad'),
(12, 'A', '1OG', 'Kinderzimmer'),
(13, 'A', '1OG', 'Buero');

-- --------------------------------------------------------

--
-- Table structure for table `node_eno_shields`
--

CREATE TABLE `node_eno_shields` (
  `created` datetime NOT NULL,
  `modified` datetime NOT NULL,
  `shield` varchar(8) NOT NULL,
  `build` varchar(2) NOT NULL,
  `floor` varchar(3) NOT NULL,
  `room` varchar(20) NOT NULL,
  `ip` varchar(15) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

--
-- Dumping data for table `node_eno_shields`
--

INSERT INTO `node_eno_shields` (`created`, `modified`, `shield`, `build`, `floor`, `room`, `ip`) VALUES
('2018-12-25 05:58:05', '2018-12-25 05:58:05', 'ffd77200', 'A', 'EG', 'Wintergarten', '192.168.155.43'),
('2019-07-07 18:24:29', '2019-07-07 18:24:29', 'ffd8d700', 'A', 'EG', 'Gang', '10.0.10.16'),
('2019-01-01 00:00:00', '2019-01-01 00:00:00', 'XX', 'XX', 'XX', 'XX', '');

--
-- Indexes for dumped tables
--

--
-- Indexes for table `node_eno_devices`
--
ALTER TABLE `node_eno_devices`
  ADD PRIMARY KEY (`deviceid`),
  ADD UNIQUE KEY `name` (`name`),
  ADD KEY `gruppe1` (`gruppe1`),
  ADD KEY `gruppe2` (`gruppe2`),
  ADD KEY `gruppe3` (`gruppe3`),
  ADD KEY `gruppe4` (`gruppe4`);

--
-- Indexes for table `node_eno_eep`
--
ALTER TABLE `node_eno_eep`
  ADD PRIMARY KEY (`eep`) USING BTREE,
  ADD UNIQUE KEY `bez` (`bez`);

--
-- Indexes for table `node_eno_room`
--
ALTER TABLE `node_eno_room`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `node_eno_shields`
--
ALTER TABLE `node_eno_shields`
  ADD UNIQUE KEY `shield` (`shield`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `node_eno_room`
--
ALTER TABLE `node_eno_room`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=14;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
```
