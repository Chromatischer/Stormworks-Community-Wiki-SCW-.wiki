In Stormworks there are two different groups of engines:

# Prefab Engines
The first group are the Prefabricated engines, these are the engines that you can access from the build menu. They come in three sizes, small medium and large. 

## Inputs Outputs and Control
All of them have inputs for Air, Fuel and outputs for exhaust as well as a cooling loop (add link) with one IN and one OUTput. They have a single crankshaft.
Each prefab engine has two logic outputs, one for the temperature, as well as a second one for the current RPS.
The throttle input takes numbers between 0 and 1. If the throttle is 0, the engine will eventually stall. If it is set to 1, the engine will increase RPS until it hit the limiter and then stop increasing. If a specific RPS value should be reached, a microcontroller (insert link) has to be used because throttle 0.5 can result in different power output depending on the demand or force that is applied to the engine.

## Examples
(Insert images as well as links and descriptions)

## Debugging / Fixing issues
There can be a lot of things going wrong whilst using these engines. If a problem is occurring it can be for a plethora of different reasons, the solutions to any problem can be as diverse as the problem itself. To simplify the debugging process you can use this step by step guide:

1. Check that everything is connected
 * Start by checking all the physical ports, like the fuel line, air and exhaust. Pay attention to the direction of the pumps.
 * Continue by checking that all the logic ports are connected. (Throttle, Starter, Electrical) as well as the outputs of the engine (RPS, temperature)
2. Check that there is a starter signal supplied to the engine, as well as throttle
3. Using the in-game tooltip check that there is flow at all of the physical ports
4. If you are using pumps, check that they are active and receiving power
5. If you are using catalytic converters check that they are oriented in the right direction
6. If the engine is running fine but loosing power as time goes on, check that the fuel tank is ventilated properly and does not have under one ATM of pressure.
7. If the engine is dying, as soon as the clutch is engaged, reduce the gear ratio as well as reduce the speed at which the clutch engages.
8. Check that all of the values are set correctly (RPS limiter of the engine as well as of the microcontroller)
9. If the engine spontaneously combusts, the problem is cooling

## Tutorials / Further resources
(links and explanations)

## Getting HELP
When asking for help on the forum (link) or discord (link) it is best practice to include:
* An exact description of the problem
* A description of the expected behavior as well as the current behavior
* A list of things that you have already tried

# Modulare Engines
The second type are modular engines, you can filter for all of their parts in the editor by typing `mod` in the search bar. These can be split up into three distinct sizes: 1x1, 3x3, 5x5. There are basic parts that are available in all of the sizes.
These parts are:
* Cylinder
* Crankshaft
* 