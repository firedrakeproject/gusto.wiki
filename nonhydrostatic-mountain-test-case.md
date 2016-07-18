This page documents our progress with implementing the non hydrostatic mountain test case as described by Melvin et. al. (QJRMS 2010). The parameters in that paper are as follows:

Domain: 144km x 35km

dx: 0.4km

dz: 0.25km

dt: 5s

N: 0.01s^-1

T(at surface): 300K

U: 10ms^-1

We run with the same parameters except that we use dx = 0.8km and dz = 0.5km and keep the same timestep since we are using a higher order scheme.

The code is run in a 2D vertical slice with a sponge layer applied to the vertical velocity in the upper 10km of the domain. The sponge term is applied implicitly and the sponge function mu is defined by:

mu = mbar * sin^2((pi/2) (z-zc)/(H-zc)) for z > zc, mu = 0 otherwise

where mubar is a constant, set to 15./dt as in Melvin et. al.

The profile of the mountain is

zs(x) = ha^2/(x^2+a^2)

where a=1km is the half width of the mountain and h=1m is the height of the mountain.

The reference solution is shown below.

[[/images/Melvin_nhmountain.jpg]]

