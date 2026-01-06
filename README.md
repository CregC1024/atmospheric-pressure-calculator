# Atmospheric Pressure Calculator for Aircraft

A C++ program that calculates atmospheric pressure and air density at aircraft altitude using the International Standard Atmosphere (ISA) model.

## Features

- Calculates atmospheric pressure at given altitude and temperature
- Outputs pressure in multiple units (Pa, hPa, inHg, PSI)
- Calculates air density
- Provides flight-relevant information including density altitude
- Uses International Standard Atmosphere (ISA) model

## How to Use

1. Compile the program:
   ```bash
   g++ -o atmospheric_pressure_calculator atmospheric_pressure_calculator.cpp
   ```

2. Run the executable:
   ```bash
   ./atmospheric_pressure_calculator
   ```

3. Enter the aircraft altitude in feet when prompted
4. Enter the outside air temperature in Celsius when prompted
5. View the calculated atmospheric pressure and related data

## Physics Model

The program uses the barometric formula:
```
P = P₀ × (T/T₀)^(gM/RL)
```

Where:
- P = pressure at altitude
- P₀ = sea level pressure (101,325 Pa)
- T = temperature at altitude (Kelvin)
- T₀ = sea level temperature (288.15 K)
- g = gravitational acceleration (9.80665 m/s²)
- M = molar mass of air (0.0289644 kg/mol)
- R = universal gas constant (8.31432 J/(mol·K))
- L = temperature lapse rate (0.0065 K/m)

## Example Output

```
Atmospheric Pressure Calculator for Aircraft
--------------------------------------------
Calculates atmospheric pressure and air density at altitude
Using International Standard Atmosphere (ISA) model

Enter aircraft altitude (feet): 30000
Enter outside air temperature (°C): -45

Results at 30000.00 ft altitude:
Temperature: -45.00°C
Atmospheric Pressure:
  30088.69 Pa
  300.89 hPa
  8.89 inHg
  4.36 PSI
Air Density: 0.46 kg/m³

Flight Information:
Pressure altitude: 30000.00 ft
Density altitude: 30000.00 ft
```

## Requirements

- C++ compiler (g++)
- Standard C++ libraries

## Author

Creg C. Sullivan Sr
