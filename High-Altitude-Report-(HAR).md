**HAR**: **H**igh **A**ltitude **R**eporter

[GitHub Repo](https://github.com/M2I-HABET/HAR)

# Introduction

HAR is named after the Norse god HÁR, the Norse god of knowledge, whose name means "high." It seemed fitting then that we name our main onboard computer HAR.  HAR is used to gather, store, and transmit data, and to perform other housekeeping tasks to keep the spacecraft functional throughout all stages of flight.

# Electrical Specification

HAR is the primary avionics system for all HABET missions. It provides a processing system, sensors, and communication functions to support all spacecraft missions.

## Electrical Overview

For all HABET missions, a few key components are needed to ensure a successful mission. To be successful, we need a system that allows us to track and communicate with the spacecraft, process sensor data, and manage power.

Generally speaking, Power and some sort of data management are usually the bare minimum needed for most payloads. However, many payloads either benefit from or require the additional items listed. Therefore, Athena was designed with all the items listed. As of the date of this document, the following features are currently provided.

| Feature | Specification |
| --- | --- |
| Power |  |
| LoRa Data link | 115,200 bps |
| Data Storage | Up to 2GB per payload |
| Data downlink | 1 packet every 4 seconds or higher. 1 packet must be under 256 bytes |
| Data uplink | 1 packet every 10 seconds or higher, 1 packet must be under 256 bytes |
| GPS Data | NMEA of the GPGGA string is available at 9600 bps |
| Video monitoring | Video stored onboard at 720p |

## Power Specification
HAR can receive power from three different sources. The first source is a standard USB-C port that delivers 5V DC power. The second is from the Li-Ion battery, which will deliver between 3.5 to 4.2 V DC. Finally, HAR can take power directly from a 5 V source through one of the IO pins on the MicroMod board. The preferred method is for HAR to draw power from a 5 V source (either USB-C or directly via the IO pin) and to have a single-cell Li-Ion battery attached.

HAR is equipped with a Li-Ion battery charging circuit that can keep the Li-Ion battery charged. HAR will automatically switch to the Li-Ion battery source if the 5 V input is lost. This can happen without triggering a brown-out condition on the microcontroller. For this reason, it is recommended to use an external power source during normal operation and switch to the backup battery only if needed. 

### A note on LoRa transmissions: 
The LoRa modules we use require a 5 V supply to deliver the full 1 watt. Testing has shown that the LoRa module delivers close to 1 watt with a fully charged Li-Ion battery. However, as that battery drains, the power output will also decrease. This is another reason the standard operations of HAR should be on a clean, regulated 5V source. 

## Data Retrieval and Storage
The MicroMod board used contains an SD card slot for a MicroSD card. The SD Card must be formatted as FAT16 or FAT32. The amount of data being stored is typically small, usually less than 2 MB. Therefore, a large SD card is not required. A 1, 4, or even 8 GB card is more than enough for the data HAR stores. The rate the data is stored is also not very high. So it does not need to be a high-speed SD card. It is recommended that a high-quality SD card from a reputable manufacture is used to help ensure data integrity. 

## Data Storage Specification
For HAR, our data is stored in a CSV file with no headers. We can use Pandas to easily import this as a Pandas dataframe which makes it easy to access and manipulate our data as needed. For HABET, HAR is stored in the following format with some example data below. Note that we store data as integers. This is more efficient than storing floating values. For that reason, we need to post-process this data. The code below reads the data, processes and converts it to floating values and any other conversion needed, updates the timestamp to include the date, and finally adds a header to the data.

| Device | GPS Time | Latitude | Longitude | Altitude | GPS Heading | GPS Speed | GPS PDOP | Pressure | Temperature | Humidity |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $HAR | 17:53:1 | 377089266 | -892166587 | 137947 | 24159052 | 385 | 138 | 100094 | 3870  | 15912 |


```Python
har_df = pd.read_csv('data/HARdata.csv')
har_df.columns =['Device','Time', 'Lat', 'Lon', 'Altitude', 'Heading','Speed','PDOP','Pressure','Temp','Humidity']
# Convert data
# Data is stored as integers for efficiency. This "unpacks" that to the proper values
har_df['Lon'] /= 10000000
har_df['Lat'] /= 10000000
har_df['Altitude'] /= 1000
har_df['Temp'] = har_df.Temp / 100
har_df['Humidity'] = har_df.Humidity / 1000
har_df['Pressure'] = har_df.Pressure / 100
har_df['Time'] = pd.to_datetime(launch_date.strftime('%Y-%m-%d ') + har_df['Time'],format='%Y-%m-%d %H:%M:%S')
har_df['Speed'] = har_df.Speed / 10
har_df['PDOP'] = har_df.PDOP / 10
har_df['Heading'] = har_df.Heading / 100000

# First, ensure that your 'Time' column is timezone-aware
har_df['Time'] = pd.to_datetime(har_df['Time']).dt.tz_localize('UTC')

# Now convert from UTC to Central Time
har_df['Time'] = har_df['Time'].dt.tz_convert('America/Chicago')
```