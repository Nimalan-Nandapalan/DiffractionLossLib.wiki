Welcome to the DiffractionLossLib wiki!

The DiffractionLossLib Excel Add-In makes the following functions available in Excel:

### CalculateDiffractionLoss(double txLat, double txLon, double TxAntennaeHeight, double rxLat, double rxLon, double RxAntennaeHeight, double frequency)

This function returns a single double for the Diffraction Loss using the Bullington Model with a Smooth Profile and Spherical Earth component.

Where:

| Argument | Details |
| -------- | ---------- |
| `txLat` | is the Latitude of the transmitter/start point in decimal degrees <br /> e.g. -33.839535 |
| `txLon` | is the Longitude of the transmitter/start point in decimal degrees <br /> e.g. 151.206946 |
| `TxAntennaeHeight` | is the height of the transmitter antennae in meters <br /> e.g. 30 | 
| `rxLat` | is the Latitude of the receiver/end point in decimal degrees <br /> e.g. -33.839535 |
| `rxLon` | is the Latitude of the receiver/end point in decimal degrees <br /> e.g. -33.839535 |
| `RxAntennaeHeight` | is the height of the receiver antennae in meters <br /> e.g. 30 | 
| `frequency` | is the frequency of the antennae in Mhz <br /> e.g. 1000 |

GetProfilePoints(double txLat, double txLon, double rxLat, double rxLon)
* TODO

GetAzimuth(double txLat, double txLon, double rxLat, double rxLon)
* TODO

GetDistance(double txLat, double txLon, double rxLat, double rxLon)
* TODO

NextLon(double lat, double lon, double az, double distance)
* TODO

NextLat(double lat, double lon, double az, double distance)
* TODO

NextPoint(double lat, double lon, double az, double distance)
* TODO