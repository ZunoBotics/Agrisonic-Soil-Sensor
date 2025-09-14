# Agrisonic Soil Sensor

ESP32-based soil monitoring system that collects multi-parameter soil sensor data, GPS location, and provides both Bluetooth and WiFi connectivity for data transmission.

## Features

- **Multi-Parameter Soil Sensing**: Moisture, temperature, conductivity, pH, nitrogen, phosphorus, potassium, salinity, TDS
- **GPS Integration**: Location tracking with TinyGPS++ library
- **Dual Connectivity**: Bluetooth Classic and WiFi HTTP server
- **Local Web Interface**: Real-time data access via HTTP endpoints
- **External Access**: Device registration system for remote connectivity
- **SD Card Logging**: Data logging capabilities (when enabled)

## Hardware Configuration

- **ESP32 Development Board**
- **RS485 Soil Sensor**: Multi-parameter sensor with 9 readings
- **GPS Module**: UART GPS with TinyGPS++ support
- **WiFi**: Built-in ESP32 WiFi for local network connectivity
- **Bluetooth**: ESP32 Bluetooth Classic for direct device pairing

## Pin Configuration

### RS485 Communication
- RX: Pin 16 (ESP32 RX2)
- TX: Pin 17 (ESP32 TX2) 
- Control: Pin 4

### GPS UART
- RX: Pin 22 (ESP32 TX)
- TX: Pin 21 (ESP32 RX)
- Baud Rate: 9600

### Network Configuration
- **Static IP**: 192.168.100.99
- **WiFi Network**: Configurable in source code
- **HTTP Server**: Port 80
- **External Access**: Requires router port forwarding (port 80)
- **Device Registration**: Automatic registration with agrisonic.zunobotics.com

## API Endpoints

### Device Status
```
GET http://192.168.100.99/status
```
Returns device information and status.

### Sensor Data
```
GET http://192.168.100.99/data
```
Returns latest sensor readings in JSON format.

### Web Dashboard
```
GET http://192.168.100.99/
```
Web interface showing device status and current readings.

## External Access Setup

### Router Port Forwarding

To enable external access, configure your router to forward port 80 to the ESP32:

1. **Access Router Admin Panel**
   - Open web browser to router IP (usually 192.168.1.1 or 192.168.100.1)
   - Login with admin credentials

2. **Configure Port Forwarding**
   - Navigate to Port Forwarding / Virtual Server settings
   - Create new rule:
     - **External Port**: 80
     - **Internal IP**: 192.168.100.99 (ESP32 static IP)
     - **Internal Port**: 80
     - **Protocol**: TCP
   - Save configuration

3. **Device Discovery**
   - Device automatically registers with agrisonic.zunobotics.com
   - Use device ID (format: `agriXXXXXX`) to connect from external networks
   - Registration updates every 5 minutes

### External Access URLs

Once port forwarding is configured:
```
http://[your-public-ip]/status     # Device status
http://[your-public-ip]/data       # Sensor data
http://[your-public-ip]/           # Web dashboard
```

### Security Considerations

- **Router Security**: Ensure router firmware is updated
- **Network Monitoring**: Monitor for unauthorized access
- **Firewall Rules**: Consider restricting access to specific IPs if needed

## Build Instructions

1. Install PlatformIO
2. Clone this repository
3. Build and upload:
```bash
pio run -t upload
```

4. Monitor serial output:
```bash
pio device monitor
```

## Data Format

Sensor data is provided in JSON format with the following structure:

```json
{
  "deviceId": "agriXXXXXX",
  "timestamp": "2023-12-01 10:30:45",
  "gps": {
    "latitude": -1.234567,
    "longitude": 36.123456,
    "altitude": 1650.5,
    "satellites": 8
  },
  "soil": {
    "moisture": 45.2,
    "temperature": 22.8,
    "conductivity": 1250,
    "pH": 6.8,
    "nitrogen": 45,
    "phosphorus": 23,
    "potassium": 180,
    "salinity": 125,
    "tds": 850
  }
}
```

## Libraries Required

- TinyGPS++ v1.0.3
- ESP32 Arduino Framework
- Standard ESP32 libraries (WiFi, Bluetooth, Preferences)

## License

MIT License - see LICENSE file for details.