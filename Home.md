The goal of this open source project is to use the flights to create Pairings, assign Pilots and FAs to Pairing and simulate flight operations. Develop a legality rule engine to identify if a Pilot or FA is legal to in the Pairing or not. Use the generated labeled data to develop a machine learning model to predict if a Pilot or FA is legal to be in the Pairing or not.

# Following are requirements
1. Use the flight data to create Pairings for a month for a given carrier code (DL, UA, etc.)
2. Create separate Pairings for Pilots and FAs.
3. Based on the carrier, identify number of Pilots Flight Attendants working and use the information to assign the Pairing.
4. Use the Pairing rules to build the pairing

## Design
Following are individual components that can be designed and developed independently

## Paring Components
Pairing Builder – For a given set of flights, carrier, number of employees, build Pilot and Flight Attendant Pairings to cover all the flights. Pairing Builder uses Pairing rule engine to build the pairings. Pairing Builder is pluggable component, that can be changed based on different set of rules.
Pairing Rule Engine – Set of rules used to build the Pairings.

## Assignment Components
Pairing Assigner – Uses assignment rules to assign Pilots and Flight Attendants to Pairing
Assignment Rule Engine – Set of rules used to assign Pilots and Flight Attendants to Pairings. 

## Simulation Components
Flight Operation Simulator – It uses the on-time arrival, various delay data from the flights and uses it to simulate flight operations
Pilot Scheduler - 

## Technical requirements
1.	Name of the project flightCrewPy
2.	Each of the above component in its own package

# Tasks
1.	Identify Pairing rules
