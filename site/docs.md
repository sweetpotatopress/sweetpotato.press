---
title: docs
x-toc-enable: true
---
find astro  
[available on codeberg](https://codeberg.org/yamlynn/astro)  
[available on github](https://github.com/sweetpotatopress/astro)  

## how to install

- install ncurses (most os have it by default)  
- `make` to build 
- `doas make install` to install
- (sudo is also acceptable)  
- type astro in the terminal to launch

## how to set default location

- open astro
- press i to open the input data menu
- search for your city
- draw the chart
- press shift + c to open config
- press tab to fill config automatically.
- press enter to save, setting the defaults for each open of astro

## colors

astro uses the ANSI 16 colors set for your terminal emulator  
red, blue, green, yellow, white and black. if you want to change the  
colors, change those in your terminal settings.   

## aspect and sign ingress find

press f to enter the 'find' menu  

leave sign empty for all signs  
fill one to restrict to a single sign, both for aspects between  

acceptable sign names  

cancer, leo, virgo, libra, scorpio, sagittarius,  
capricorn, aquarius, pisces, aries, taurus, gemini  
can, leo, vir, lib, sco, sag,  
cap, aqu, pis, ari, tau, gem  

acceptable planet names  

saturn, jupiter, mars, sun, venus, mercury, moon  
south node, north node, pluto, uranus, neptune  
sa, ju, ma, su, ve, me, mo,  
so, no, pl, ur, ne  

aspect and orb is in degrees  

## fixed stars

currently there are 33 available fixed stars in astro, the selection of what draws can be toggled in the default config. pressing shift + c  
edit ui.c .pl_sym star names if wanting different selection of stars, check the swisseph sefstars_dat files for acceptable names, though most are what you would expect. it takes lowercase names.  

## contribution guidelines

- snake_case, MACRO in all caps
- no strcpy
- no continue. 
- no typedef  
- brackets on their own line  
- a sense of love  
- must compile on both bsd and linux  
- if building on linux, test with the command below.  
`make CFLAGS="-O1 -g -fno-omit-frame-pointer -fanalyzer -fsanitize=address,undefined,leak,float-divide-by-zero"`

## 0 indexed swiss ephemeris

if youre familiar with the swiss ephemeris you will know its house calculations are
all 1 indexed. i changed that, all swe_ functions are 0 aligned in astro. that is
house 1 = 0, 2 = 1, etc.   

in the spirit of choice, the deprecated 0 indexed swiss ephemeris 2.10.04 is available here  
[on codeberg](https://codeberg.org/yamlynn/swisseph2)  
i dont know why anyone would choose to use it over 3, already packaged with astro,  
which runs smoother and has a longer time range. but its there for now.   

## vedic / joytish astrology

currently there is no plan to integrate its techniques into astro. this is due to a large respect for the system and its practitioners. i have not studied their art nor do i have anyone close to me who has. due to that, i do not feel comfortable adding its techniques as i would not be able to maintain them. someday this may change, if the right circumstances arise. :)  

---
