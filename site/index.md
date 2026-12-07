---
title: sweetpotato.press
x-toc-enable: false
...

home of free astrology software *astro*  
[available on codeberg](https://codeberg.org/yamlynn/astro)  
[available on github](https://github.com/sweetpotatopress/astro)  
---

astro is simple, terminal based, astrology software for linux and bsd systems including 
chart animation, transits, synastry, zodiacal releasing, solar returns, saving/loading charts, realtime updates, up to 10 concurrent charts, and more. the data is easily accessible, front and center, for fast reading and delineations, in a compact form factor to easily work with desktop environment windows or window manager scratchpads.

[instructions for easier use of astro here](docs.md)

come say hi on [libera.chat](https://libera.chat) channel #astro

![birth chart drawn with astro](../img/astro.png)  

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

---
