# Maltego Integration
# GreyNoise
## Supported API Endpoints

#### API v2

All @GreyNoise API v2 endpoints are supported that integrate with [Maltego] entities and includes the following:

1. [IP Quick Check](https://developer.greynoise.io/reference#quickcheck-1)
1. [IP Context](https://developer.greynoise.io/reference#noisecontextip-1)

# Maltego
## Installation

The **[Maltego Transform Hub](https://github.com/cmlh/greynoise-maltego/wiki/Maltego-Integration#maltego-transform-hub) is the preferred installation method** for end users with Maltego clients from [v3.6 "Chlorine" release](http://maltego.blogspot.com.au/2015/02/calling-all-transform-writers-and.html) and onwards, including the "CE" (Community Edition), "Classic" and "XL" of ["m4"](http://maltego.blogspot.com/2016/05/maltego-4-its-finally-time.html).

End users with Maltego clients prior to the [v3.6 "Chlorine" release](http://maltego.blogspot.com.au/2015/02/calling-all-transform-writers-and.html), i.e. v3.3 "Radium", v3.4 "Tungsten" and v.3.5 "Carbon" are **no longer supported** due to the rotation of the X.509 Certificate in these versions [of the Maltego clients].

## Maltego Transform Hub
The @GreyNoise Maltego integration can be installed with the Maltego Transform Hub by dragging the mouse over and then clicking the _"Install"_ button as per the following screenshot of the Maltego Client User Interface (UI):

![m4 Transform Hub](https://raw.githubusercontent.com/cmlh/greynoise-maltego/gh-pages/images/m4-GreyNoise-Transform_Hub-Select-Install.png)

## Maltego Configuration File
The Maltego Configuration File is available on GitHub as [`Maltego-Configuration-GreyNoise.mtz`](https://raw.githubusercontent.com/cmlh/GreyNoise-Maltego/master/Maltego-Configuration/Maltego-Configuration-GreyNoise.mtz)

## Maltego Configuration

### Entities
#### Custom Entities
The "_Node_" `cmlh.Node` hidden entity is added to support the `Not Spoofable`, `TOR` et al flags.

### Transform Seed
The Maltego Transform Seed is hosted at [`https://cetas.paterva.com/TDS/runner/showseed/GreyNoise`](https://cetas.paterva.com/TDS/runner/showseed/GreyNoise)

### Transforms
1. From "_IP Address_" to [IP Quick Check](https://developer.greynoise.io/reference#quickcheck-1)
1. From "_IP Address_" to [IP Context](https://developer.greynoise.io/reference#noisecontextip-1)

### Machines
There is a single Maltego Machine labelled `GreyNoise v3`. 

![Start a Maltego Machine](https://raw.githubusercontent.com/cmlh/Maltego-GreyNoise/gh-pages/images/m4-GreyNoise-Start_a_Machine.png)

![Maltego Machines Menu](https://raw.githubusercontent.com/cmlh/greynoise-maltego/gh-pages/images/m4-GreyNoise-Machines.png)

## Recommended Workflow
The GreyNoise [Maltego Machines](https://github.com/cmlh/greynoise-maltego/wiki/Maltego-Integration#maltego-machines) follow these approaches.

### API v2
1. Select all "_IP Addresses_" `maltego.IPv4Address` Maltego Entities and execute the [IP Quick Check](https://developer.greynoise.io/reference#quickcheck-1) Transform
1. Select all "_IP Addresses_" `maltego.IPv4Address` Maltego Entities and execute the [IP Context](https://developer.greynoise.io/reference#noisecontextip-1) Maltego Transform.

## Example Graphs
The [`GreyNoise-Maltego_Graph.mtgl` file](https://github.com/cmlh/greynoise-maltego/tree/master/GreyNoise-Maltego_Graph)



 