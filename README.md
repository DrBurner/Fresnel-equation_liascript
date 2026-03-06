<!--
author:   Carsten Brenner

email:    carsten.brenner@ruhr-uni-bochum.de

version:  1.0

language: en

narrator: US English Female

@ref: <lia-keep>
  <a href="javascript:void(0)"
   onclick="
     location.hash = '@2';

     setTimeout(() => {
       const img = document.querySelector('#@1');
       if (!img) return;

       img.scrollIntoView({ behavior: 'smooth' });

       const previousTransition = img.style.transition;
       img.style.transition = 'outline 0.3s ease';
       img.style.outline         = '4px solid #FFD54F';
       img.style.outlineOffset   = '4px';

       setTimeout(() => {
         img.style.outline       = '';
         img.style.outlineOffset = '';
         img.style.transition    = previousTransition;
       }, 1200);
     }, 500);
   ">
  @0
  </a>
  </lia-keep>

@Fig: @[ref(Fig. @0,fig-@0)](@1)

@Eq: @[ref(Eq. @0,eq-@0)](@1)

-->

To see this document as an interactive LiaScript rendered version, click on the following link/badge:
[![LiaScript](https://raw.githubusercontent.com/LiaScript/LiaScript/master/badges/course.svg)](https://liascript.github.io/course/?https://raw.githubusercontent.com/DrBurner/Fresnel-equation_liascript/main/README.md)

# Fresnel Equations

	--{{0}}--
This course should help you to understand the derivation of the Fresnel equations. 


{{0}}
<section>
The power ratio of reflected and refracted waves at any interface can be described with the Fresnel equations. This course provides you with a walkthrough from basic principles to the Fresnel equations. For self study you should select *Textbook* or *Slides* mode, from the menu bar.

**Required knowledge**

- Basic definitions and trigonometry: plane of incidence, tangential field components, orthogonality of E- and B- field, sine, cosine, tangens
- Polarisation of electromagnetic waves
- Snell's law of refraction
- Some spatial visualization ability

**Learning outcomes**

- You can calculate the power splitting of electromagnetic waves at interfaces depending on the polarisation
- You can identify the Brewster angle and the critical angle from plots based on the Fresnel equations
- You can explain, why the phase plots of the Fresnel equations differ in literature
- You are able to derive the Fresnel equations for a different definition of the setup
- You know which impact reflection and or transmission have for certain types of polarisation
</section>


--{{1}}--
We start with a description of the setup. Take your time to check the orientation of all field components and angles. Starting from the rule that tangential components at an interface have to be continuous we will first calculate the coefficients for the E-field perpendicular to the plane of incidence (TE or $E_s$). In the second step we calculate the coefficient for the E-field parallel to the plane of incidence (TM or $E_p$).

{{1}}
<section>
**Structure**

1. **Description of setup**: Pay attention to the detail
2. **Calculating $E_s$**: Reflection ($r_s$) and transmission ($t_s$) coefficient for TE components
3. **Calculating $E_p$**: Reflection ($r_p$) and transmission ($t_p$) coefficient for TM components
4. **Application of the equations**: Brewster angle, Phase change at total internal reflection, ...
</section>

## Approach

{{0}}
1. Define all relevant field components for the calculation
--{{0}}--
  We will discuss the naming of all field components first.

{{1}}
2. Use physical laws to reduce dependencies to refractive indices ($n_1,n_2$) and incident angle ($\Theta_i$).
--{{1}}--
The relevant physical laws are mainly given by *Snell's law*, the orthogonality of electric and magnetic field connected by the permeability (here µ=1), and the continuity of tangential field components at interfaces.

{{2}}
3. Describe reflection and transmission coefficients as ratios between the corresponding field compoents.
--{{2}}--
At the end we will have two reflection coefficents (one for TE and one for TM) and two transmission coefficients, e.g. the reflection coefficient for TE waves is the ratio of the reflected s-polarised E-field and the incoming s-polarised E-field. 

{{3}}
4. Check special cases (Brewster angle, total internal reflection)
--{{3}}--
There will be an angle where no TM field components will be reflected. This is the so-called Brewster angle which exists for internal as well as for external reflection. For internal reflection, the coefficents are going to be complex. As a consequence, a phase difference between TE and TM components is introduced which results in a polarisation change (for light which is not fully TE or TM).



### Naming of field components

{{0}}
<section>
The *Fresnel equations* can be used to calculate the reflection and transmission coefficient of light at interfaces. To calculate the coefficients we need the E-field as well as the B-field. Furthermore we have to take care for the orientation of all field components. In this document different terms and indices for the electric field components which are perpendicular and parallel to the plane of incidence will be used:

| E-field                             | Option 1 | Option 2           | Option 3                |
|-------------------------------------|----------|--------------------|-------------------------|
| parallel to plane of incidence      | index: p | index: $\parallel$ | TM: transverse magnetic |
| perpendicular to plane of incidence | index: s | index: $\perp$     | TE: transverse electric |

In the following pictures you should pay attention to:

* Orientation of the coordinate system
* indices for incident *(i)*, reflection *(r)*, and transmission *(t)*
* indices for perpendicular *(s)* and parallel *(p)* field components in respect to the plane of incidence
</section>

--{{1}}--
As you really have to care for the details, we do a small quiz.

{{1}}
<section>
Let's check: Which field components are described by $E_{pt}$

-[[ ]] reflected TE components
-[[ ]] perpendicular polarisation of the refracted E-field
-[[x]] refracted TM components
-[[ ]] parallel polarisations of the reflected field
-[[?]] Think about the connection between transmission and reflection or refraction
-[[?]] **TE**: transverse electric field -> different name for **s-polarised** E-field components. **TM**: transverse magnetic field -> different name for **p-polarised** E-field components
***
- $E_{pt}$ shows the transmitted (*r:* refracted) E-field with parallel polarisation (*p:* TM) in respect to the plane of incidence 
- reflected TE components $\rightarrow E_{se}$
- perpendicular polarisation of the refracted E-field $\rightarrow E_{st}$
- parallel polarisations of the reflected field $\rightarrow E_{pr}$
***
</section>


### sketch for TE
{{0}}
<section>
@[Fig(Fresnel-TE)](#sketch-for-TE) shows all necessary compoenents to calculate $r_s$ and $t_s$. 

![Fresnel overview to for perpendicular E-field components](pics/FresnelEs.png"Fresnel_TE: Relevant field components at the interface. Pay attention to the coordinate system for all three projections")<!-- id="fig-Fresnel-TE" -->

For the calculation of the coefficients we have to keep in mind that the tangential components are continuous. For the calculation of the TE components, these are all $E_s$ but also all $B_p$ components. Therefore the center part of the figure shows all tangential components at the interface.

> The orientation of all field components in this sketch is somewhat arbitrary. A change of any orientation will result in a slightly different set of Fresnel equations (mostly ± changes)
</section>

--{{0}}-- 
The concept of continuous tangential field components results in the equations on the right. One option to derive the equations is based on a circle around the interface line: You can take your finger and draw a circle around the interface line. Field components going in the direction of your finger movement are added, while the reverse orientation results in subtraction. The total sum of your circle has to be 0. If you do a clockwise circle starting at the top in the upper picture you get: $-E_{st} + E_{si} + E_{sr} = 0$.

### sketch for TM
{{0}}
<section>
@[Fig(Fresnel-TM)](#sketch-for-TM) shows the components which are needed to determine $r_p$ and $t_p$.

![Fresnel overview to for parallel E-field components](pics/FresnelEp.png"Fresnel_TM: Relevant field components at the interface. Pay attention to the coordinate system for all three projections")<!-- id="fig-Fresnel-TM" -->
</section>

--{{0}}--
In contrast to @[Fig(Fresnel-TE)](#sketch-for-TE) the appearance of the angles and refractive index in the equation changed.

## Fresnel coefficients

### $r_s$ and $t_s$
![Fresnel overview to for perpendicular E-field components](pics/FresnelEs.png"Field components at the interface. Pay attention to the coordinate system for all three projections")


{{0}}
<section>
We start with the condition for the tangential magnetic field components (lower right figure):

$$ B_{pr} \cos(\Theta_r) - B_{pi} \cos(\Theta_i) = -B_{pt} \cos(\Theta_t)$$
</section>

--{{0}}--
Picture is the same like before.

{{1}}
<section>
For non-magnetic materials $(\mu = 1)$ we can use $B_p = \frac{nE_s}{c_0}$.

Furthermore incident angle and reflected angle are identical $(\Theta_i = \Theta_r)$

$$ \Rightarrow n_1 E_{sr} \cos(\Theta_i) - n_1 E_{si} \cos(\Theta_i) = -n_2 E_{st}\cos(\Theta_t)\quad (1)$$

---
</section>


{{2}}
<section>
To calculate the reflection ratio, we have to remove the transmitted field component $(E_{st})$ from the equation.

We use the condition for the tangential electric field components (upper right figure, $E_{si} + E_{sr} = E_{st}$).

$$ \Rightarrow n_1 E_{sr} \cos(\Theta_i) - n_1 E_{si} \cos(\Theta_i) = -n_2 (E_{si} + E_{sr}) \cos(\Theta_t) $$
</section>

{{3}}
<section>
Sorting of the equation results in the ratio of $E_{sr}$ and $E_{si}$ which corresponds to the reflection coefficient

$$ \Leftrightarrow E_{sr} \left[ n_1 \cos(\Theta_i) + n_2 \cos(\Theta_t) \right] = E_{si} \left[ n_1 \cos(\Theta_i) - n_2 \cos(\Theta_t) \right] $$

$$ \Rightarrow r_s = \frac{E_{sr}}{E_{si}} = \frac{n_1 \cos(\Theta_i) - n_2 \cos(\Theta_t)}{n_1 \cos(\Theta_i) + n_2 \cos(\Theta_t)} $$

---
</section>

{{4}}
<section>
To calculate the transmission ratio, we have to remove the reflected field component $(E_{sr})$ from Eq.1.

Again, we use the condition for the tangential electric field components $(E_{sr} = E_{st} - E_{si})$.

$$ \Rightarrow n_1 (E_{st} - E_{si}) \cos(\Theta_i) - n_1 E_{si} \cos(\Theta_i) = -n_2 (E_{st}) \cos(\Theta_t) $$
</section>

{{5}}
<section>
Sorting of the equation results in the ratio of $E_{st}$ and $E_{si}$ which corresponds to the transmission coefficient

$$ \Leftrightarrow E_{st} \left[ n_1 \cos(\Theta_i) + n_2 \cos(\Theta_t) \right] = E_{si} \left[ n_1 \cos(\Theta_i) + n_1 \cos(\Theta_i) \right] $$

$$ \Rightarrow t_s = \frac{E_{st}}{E_{si}} = \frac{2 n_1 \cos(\Theta_i)}{n_1 \cos(\Theta_i) + n_2 \cos(\Theta_t)} $$

---
</section>

### $r_p$ and $t_p$
![Fresnel overview to for parallel E-field components](pics/FresnelEp.png"Field components at the interface. Pay attention to the coordinate system for all three projections")

{{0}}
<section>
We start with the condition for the tangential magnetic field components:

$$ B_{si} + B_{sr} = B_{st} $$

$$ n_1 E_{pi} + n_1 E_{pr} = n_2 E_{pt} $$
</section>

{{1}}
<section>
The condition for the electric field components is:

$$ E_{pi} \cos(\Theta_i) - E_{pr} \cos(\Theta_i) = E_{pt}\cos(\Theta_t) $$

---
</section>


{{2}}
<section>
To calculate the reflection ratio, we have to remove the transmitted field component $(E_{pt})$.

This time we use the condition for the tangential magnetic field components $ \left( E_{pt} = \frac{n_1 E_{pi}}{n_2} + \frac{n_1 E_{pr}}{n_2} \right) $.

$$ \Rightarrow E_{pi}\cos(\Theta_i) - E_{pr} \cos(\Theta_i) =  \left( \frac{n_1 E_{pi}}{n_2} + \frac{n_1 E_{pr}}{n_2} \right) \cos(\Theta_t) $$
</section>

---
{{3}}
<section>
Sorting of the equation results in the ratio of $E_{pr}$ and $E_{pi}$ which corresponds to the reflection coefficient

$$ \Leftrightarrow E_{pi} \left[\cos(\Theta_i) + \frac{n_1}{n_2} \cos(\Theta_t) \right] = E_{pr} \left[ \cos(\Theta_i) - \frac{n_1}{n_2} \cos(\Theta_t) \right] $$

$$ \Rightarrow r_p = \frac{E_{pr}}{E_{pi}} = \frac{n_2 \cos(\Theta_i) - n_1 \cos(\Theta_t)}{n_2 \cos(\Theta_i) + n_1 \cos(\Theta_t)} $$

---
</section>

{{4}}
<section>
To calculate the transmission ratio, we have to remove the reflected field component $(E_{pr})$.

Again, we use the condition for the tangential electric field components $(E_{pr} = \frac{n_2}{n_1} E_{pt} - E_{pi})$.

$$ \Rightarrow  E_{pi} \cos(\Theta_i) + \left[ E_{pi} - \frac{n_2}{n_1} E_{pt} \right] \cos(\Theta_r) = E_{pt} \cos(\Theta_t) $$
</section>

{{5}}
<section>
Sorting of the equation results in the ratio of $E_{pt}$ and $E_{pi}$ which corresponds to the transmission coefficient

$$ \Leftrightarrow E_{pi} \left[ \cos(\Theta_i) + \cos(\Theta_i) \right] = E_{pt} \left[ \cos(\Theta_t) + \frac{n_2}{n_1} \cos(\Theta_i) \right] $$

$$ \Rightarrow t_p = \frac{E_{pt}}{E_{pi}} = \frac{2 n_1 \cos(\Theta_i)}{n_2 \cos(\Theta_i) + n_1 \cos(\Theta_t)} $$

---
</section>


### Summary

{{0}}

If we define our situation as given in @[Fig(Fresnel-TE)](#sketch-for-TE) and @[Fig(Fresnel-TM)](#sketch-for-TM), the reflection and transmission coefficients of the field components are: 

$$r_s = \frac{E_{sr}}{E_{si}} = \frac{n_1 \cos(\Theta_i) - n_2 \cos(\Theta_t)}{n_1 \cos(\Theta_i) + n_2 \cos(\Theta_t)} $$

$$t_s = \frac{E_{st}}{E_{si}} = \frac{2 n_1 \cos(\Theta_i)}{n_1 \cos(\Theta_i) + n_2 \cos(\Theta_t)} $$

$$r_p = \frac{E_{pr}}{E_{pi}} = \frac{n_2 \cos(\Theta_i) - n_1 \cos(\Theta_t)}{n_2 \cos(\Theta_i) + n_1 \cos(\Theta_t)}$$

$$t_p = \frac{E_{pt}}{E_{pi}} = \frac{2 n_1 \cos(\Theta_i)}{n_2 \cos(\Theta_i) + n_1 \cos(\Theta_t)} $$

{{1}}
<section>
In literature you will find a lot of different equations based on:

- different orientation of the field components in the problem description
- different definition of the angles (e.g. reflection angle between reflected ray and optical axis on *transmission side* of the interface)
- trigonometric identities
</section>

{{2}}
<section>
- There will always be a incident angle where $r_p=0$. The corresponding angle is called [Brewster angle](#Brewster-angle). Reflected light will be TE polarised.
- For internal reflection ($n_2 > n_1$) and large angles there is no real solution from Snell's law for the transmitted and refracted light. $\Theta_t$ would be larger than $90^\circ$. As a consequence total internal reflection occurs ($r_s=r_p=1$). The condition is $\Theta_i > \arcsin\big(\frac{n_2}{n_1}\big)$. The corresponding angle is called critical angle $\Theta_c = \arcsin\big(\frac{n_2}{n_1}\big)$.
</section>

### Graphs for amplitude

<section>

Now it is time to play around a little bit. You can change the values of $n_1$ and $n_2$ to see the impact of different refractive indices. 

Some comments on the transmitted field components:

* The transmitted field amplitude can be larger than the incoming amplitude, if the reflected amplitude compensates for that.
* In the graphs, everything above a value of 2.0 is clipped
* Transmitted intensity does not correspond to squared transmission coefficient due to definition of intensity (see [wikipedia](https://en.wikipedia.org/wiki/Fresnel_equations#Complex_amplitude_reflection_and_transmission_coefficients) for more details)

$n_1 =$ <script input="range" step="0.1" min="1" max="4" value="1"  output="n1">@input</script>,
$n_2 =$ <script input="range" step="0.1" min="1" max="4" value="1.5"  output="n2">@input</script>

<script run-once modify="false" style="display: inline-block; width: 100%;">

function round3(x) {
	return Math.round(x*1000)/1000
}

function calcCoeff(thetaInDeg,type){
// type 0=rs, 1=rp, 2=ts, 3=tp
	var ti = thetaInDeg * Math.PI/180
	var arg = @input(`n1`)/@input(`n2`) * Math.sin(ti)
	if ((type < 2) && ((arg < -1) || (arg > 1))) {return 1.0}
	if ((type > 1) && ((arg < -1) || (arg > 1))) {return 0.0}
	var to = Math.asin(arg)
	if (type == 0) {return (@input(`n1`)*Math.cos(ti)-@input(`n2`)*Math.cos(to)) / (@input(`n1`)*Math.cos(ti)+@input(`n2`)*Math.cos(to))}
	if (type == 1) {return (@input(`n2`)*Math.cos(ti)-@input(`n1`)*Math.cos(to)) / (@input(`n2`)*Math.cos(ti)+@input(`n1`)*Math.cos(to))}
	if (type == 2) {return (2* @input(`n1`)*Math.cos(ti)) / (@input(`n1`)*Math.cos(ti)+@input(`n2`)*Math.cos(to))}
 	if (type == 3) {return (2* @input(`n1`)*Math.cos(ti)) / (@input(`n2`)*Math.cos(ti)+@input(`n1`)*Math.cos(to))}
	return 0.0
}

function generateAngles() {
    let data = [];
    for (let theta = 0; theta <= 90; theta += 0.5) {data.push(theta);}
    return data;
}

var angles = generateAngles()
var rsData = angles.map( (a) => [a, round3(calcCoeff(a,0))])
var rpData = angles.map( (a) => [a, round3(calcCoeff(a,1))])
var tsData = angles.map( (a) => [a, round3(calcCoeff(a,2))])
var tpData = angles.map( (a) => [a, round3(calcCoeff(a,3))])

function makeTitle() {
	if (@input(`n1`) > @input(`n2`))
	{ return '(internal reflection)' } 
	else { return '(external reflection)' }
}

function getBrewsterDeg() {
	return Math.atan(@input(`n2`) / @input(`n1`))* 180 / Math.PI
}

let option = {
  animation: false,
  title: { text: 'Field components ' +  makeTitle() },
  legend: 
	{
		right: '10%',
		data: [{name: 'r⊥'},{name: 'r∥'},{name: 't⊥'},{name: 't∥'}],
		selected: {
			't⊥': false,
			't∥': false
		},
	},
  tooltip: { trigger: 'axis'  },
  xAxis: {min: 0, max: 90, name: ' θi / (°)'},
  yAxis: {min: -1, max: 2, name: 'r,t'},
  dataZoom: [{
        type: 'select',
        startValue: 0,
        endValue: 90
    }, {
        type: 'select',
        yAxisIndex: [0],
        startValue: -1,
        endValue: 2
    }],
      series: [
        {
            name: 'r⊥',
			type: 'line',
            showSymbol: false,
            data: rsData,
        },
        {
            name:  'r∥',
			type: 'line',
            showSymbol: false,
            data: rpData,
			markPoint: {
				data: [
				{ 
					name: 'Brewster',
					value: 'Brewster',
					coord: [getBrewsterDeg(),0],
					symbol: 'circle',
					label: {fontWeight: 'bold', position: 'top', fontSize: 14},
					symbolSize: 15,
					itemStyle: {opacity: 0.5},
				}],
			}
        },
		{
            name: 't⊥',
			type: 'line',
            showSymbol: false,
            data: tsData,
        },
        {
            name: 't∥',
			type: 'line',
            showSymbol: false,
            data: tpData,
        }
    ],
}
"HTML: <lia-chart option='" + JSON.stringify(option) + "'></lia-chart>"
</script>

<script run-once modify="false" style="display: inline-block; width: 100%">

function round3(x) {
	return Math.round(x*1000)/1000
}

function calcCoeff(thetaInDeg,type){
// type 0=rs, 1=rp, 2=ts, 3=tp
	var ti = thetaInDeg * Math.PI/180
	var arg = @input(`n1`)/@input(`n2`) * Math.sin(ti)
	if ((type < 2) && ((arg < -1) || (arg > 1))) {return 1.0}
	if ((type > 1) && ((arg < -1) || (arg > 1))) {return 0.0}
	var to = Math.asin(arg)
	if (type == 0) {return (@input(`n1`)*Math.cos(ti)-@input(`n2`)*Math.cos(to)) / (@input(`n1`)*Math.cos(ti)+@input(`n2`)*Math.cos(to))}
	if (type == 1) {return (@input(`n2`)*Math.cos(ti)-@input(`n1`)*Math.cos(to)) / (@input(`n2`)*Math.cos(ti)+@input(`n1`)*Math.cos(to))}
	if (type == 2) {return (2* @input(`n1`)*Math.cos(ti)) / (@input(`n1`)*Math.cos(ti)+@input(`n2`)*Math.cos(to))}
 	if (type == 3) {return (2* @input(`n1`)*Math.cos(ti)) / (@input(`n2`)*Math.cos(ti)+@input(`n1`)*Math.cos(to))}
	return 0.0
}

function generateAngles() {
    let data = [];
    for (let theta = 0; theta <= 90; theta += 0.5) {data.push(theta);}
    return data;
}

var angles = generateAngles()
var rsData = angles.map( (a) => [a, round3(calcCoeff(a,0))])
var rpData = angles.map( (a) => [a, round3(calcCoeff(a,1))])
var tsData = angles.map( (a) => [a, round3(calcCoeff(a,2))])
var tpData = angles.map( (a) => [a, round3(calcCoeff(a,3))])

function makeTitle() {
	if (@input(`n1`) > @input(`n2`))
	{ return '(internal reflection)' } 
	else { return '(external reflection)' }
}

function getBrewsterDeg() {
	return Math.atan(@input(`n2`) / @input(`n1`))* 180 / Math.PI
}

let option = {
  animation: false,
  title: { text: 'Intensity components ' +  makeTitle() },
  legend: 
	{
		right: '10%',
		data: [{name: 'R⊥'},{name: 'R∥'},{name: 'T⊥'},{name: 'T∥'}],
		selected: {
			'T⊥': false,
			'T∥': false
		},
	},
  tooltip: { trigger: 'axis'  },
  xAxis: {min: 0, max: 90, name:'θi / (°)'},
  yAxis: {min: -0.1, max: 1.1, name: 'R,T'},
  dataZoom: [{
        type: 'select',
        startValue: 0,
        endValue: 90
    }, {
        type: 'select',
        yAxisIndex: [0],
        startValue: -1,
        endValue: 2
    }],
      series: [
        {
            name: 'R⊥',
			type: 'line',
            showSymbol: false,
            data: rsData.map( (x) => [x[0], round3(Math.pow(x[1],2))]),
        },
        {
            name:  'R∥',
			type: 'line',
            showSymbol: false,
            data: rpData.map( (x) => [x[0], round3(Math.pow(x[1],2))]),
			markPoint: {
				data: [
				{ 
					name: 'Brewster',
					value: 'Brewster',
					coord: [getBrewsterDeg(),0],
					symbol: 'circle',
					label: {fontWeight: 'bold', position: 'top', fontSize: 14},
					symbolSize: 15,
					itemStyle: {opacity: 0.5},
				}],
			}
        },
		{
            name: 'T⊥',
			type: 'line',
            showSymbol: false,
            data: rsData.map( (x) => [x[0], round3(1- Math.pow(x[1],2))]),
        },
        {
            name: 'T∥',
			type: 'line',
            showSymbol: false,
            data: rpData.map( (x) => [x[0], round3(1-Math.pow(x[1],2))]),
        }
    ],
}
"HTML: <lia-chart option='" + JSON.stringify(option) + "'></lia-chart>"
</script>

</section>


### Brewster angle

{{0}}
<section>
When using the graphs in the previous section you can recognize that the sign for $r_s$ is independent of the angle:

* $r_s > 0$ for internal reflection ($n_1 > n_2$).
* $r_s < 0$ for external reflection ($n_1 < n_2$). 
</section>

--{{0}}--
<section>
If $r_s < 0$, the interpretation is that the arrow in our overview sketch is drawn in the wrong direction. Field components pointing out of the plane of incidence, which are externally reflected, will be pointing into the plane of incidence after the reflection. Nonetheless we will stick to our sketch as we do not want to introduce more branches in our calculation process by increasing the number of sketches.
</section>

{{1}}
<section>
Consequently:

> - The sign of $r_s$ will be constant 
> - If incident light on an interface contains parts which are TE (s-polarised), the reflected will contain TE polarised light as well
</section>

{{2}}
<section>
For $r_p$ we have a different situation: The sign of $r_p$ will change between small input angles and large input angles. As a consequence there will be an angle where no TM (p-polarised) light is reflected ($r_p$ = 0). This angle is called *Brewster angle* $(\Theta_B)$.

With some trigonometry you can calculate 

$$\Theta_B = \arctan\left(\frac{n_2}{n_1}\right)$$
</section>

--{{2}}--
Or: The Brewster angle refers to the incidence angle, where the propagation direction of the reflected light is perpendicular to the propagation direction of the transmitted light.

{{3}}
<section>
Consequently:

> If light is incident on an interface at the **Brewster angle**, there will be **no TM (p-polarised) components in the reflected beam**
</section>

--{{3}}--
Light hitting an interface at the Brewster angle will result in completely s-polarised reflection (if the incident light has s-polarised components). The transmitted light will be of mixed polarisation (if the incident light has s- and p-polarised field components)


## Phase

For the following discussion we will ignore evanescent waves (transmitted field components in case of total internal reflection) and focus mostly on the reflected parts of your incident light. Furthermore, if you use a program/tool which can handle complex numbers, you do not really have to care for the mathematical details. 

Example [julia](https://julialang.org/) code:

```julia +FresnelReflection.jl
# calculation of refracted angle
Θo(n1,n2,Θi)    = (n1/n2 * sin(Θi) > 1.0) ? Θi : asin(n1/n2 * sin(Θi))

# trigonometric identity of cos(Θt) to use complex representation
cosΘt(n1,n2,Θi) = sqrt(Complex(1-((n1/n2*sin(Θi))^2)))

# Fresnel equations
rs(n1,n2,Θi) = (n1*cos(Θi) - n2*cosΘt(n1,n2,Θi))/(n1*cos(Θi) + n2*cosΘt(n1,n2,Θi))
rp(n1,n2,Θi) = (n2*cos(Θi) - n1*cosΘt(n1,n2,Θi))/(n2*cos(Θi) + n1*cosΘt(n1,n2,Θi))

# Calculation of reflection coefficients for varying incidence angles
n1  = 1.0
n2  = 1.5
Θi  = LinRange(0,π/2-0.1,200)
r_s = rs.(n1,n2,Θi)
r_p = rp.(n1,n2,Θi)

# Amplitude & Phase of r_s
abs.(r_s)
angle.(r_s)
```

### No total internal reflection

{{0}}
<section>
Most of the time, you can read the phase from the amplitude diagrams. If $r_{s} < 0$ (or  $r_{p} < 0$), this corresponds to a phase shift of $\pi$. For incident light which is **completely TE or TM** polarised, this has **no relevant impact**.
</section>

--{{0}}-- 
<section>
Be aware that the phase shift is given in relation to the direction of the output vector in the corresponding sketch. A negative $r$ corresponds to a field direction $E_{r}$ which is opposite to the vector in the sketch.
</section>


### Total internal reflection

{{0}}
<section>
For **total internal reflection things get more complicated**: 

To calculate the phase change in the case of total internal reflection we have to rewrite the equation for the reflection coefficient:

$$ r_s = \frac{E_{sr}}{E_{si}} = \frac{n_1 \cos(\Theta_i) - n_2 \cos(\Theta_t)}{n_1 \cos(\Theta_i) + n_2 \cos(\Theta_t)} $$

</section>

--{{0}}--
Again: you do not have to implement this, if your calculation tool is capable of complex trigonometric calculations.


{{1}}
<section>
We use trigonmetric identities and Snell's law to rewrite $\cos(\Theta_t)$:

$$ n_1 \sin(\Theta_i) = n_2 \sin(\Theta_t) \Leftrightarrow \sin(\Theta_t) = \frac{n_1}{n_2} \sin(\Theta_i)$$

$$ \cos(\Theta_t) = \sqrt{1 - \sin^2(\Theta_t)} = \frac{n_1}{n_2}\sqrt{\left( \frac{n_2}{n_1} \right)^2 -  \sin^2(\Theta_i)} $$

We define $ \alpha = \left( \frac{n_2}{n_1} \right)^2 -  \sin^2(\Theta_i) $ and get:

$$ \Rightarrow r_s = \frac{\cos(\Theta_i) - \sqrt{\alpha}}{\cos(\Theta_i) + \sqrt{\alpha}} $$
</section>


{{2}}
<section>
For  total internal reflection occurs and $\alpha$ becomes negative. Consequently $r_s$ is going to be a complex value. 

$$ \sin(\Theta_i) > \frac{n_2}{n_1} \Rightarrow \alpha < 0 $$

$$ \Rightarrow r_s = \frac{\cos(\Theta_i) - j \sqrt{-\alpha}}{\cos(\Theta_i) + j\sqrt{-\alpha}} $$

$$ \Rightarrow r_s = \frac{\cos^2(\Theta_i) + \alpha - 2j\cos(\Theta_i) \sqrt{-\alpha}}{\left(\cos(\Theta_i) + j\sqrt{-\alpha}\right)\left(\cos(\Theta_i) - j\sqrt{-\alpha}\right)} $$
</section>

{{3}}
<section>
Looks a little bit intimidating, but we are only interested in the angle of $r_s$. Based on $E_{sr} = r_s E_{si}$ the angle corresponds to the phase change of the field due to the reflection. 

To calculate the angle, the denominator is not relevant and we get: 

$$ \angle(r_s) = \arctan\left( \frac{-2 \cos(\Theta_i) \sqrt{-\alpha}}{\cos^2(\Theta_i) + \alpha}\right) $$
</section>

{{4}}
<section>
For the TM field components, we can calculate in the same manner. The result will be a different phase change for the TM components. 

$$ \angle(r_p)  = \arctan\left( \frac{-2 \cos(\Theta_i) \sqrt{-\alpha}}{\left(\frac{n_2}{n_1}\right)^2\cos^2(\Theta_i) + \left(\frac{n_1}{n_2}\right)^2\alpha}\right) $$

The total change in phase between TE and TM components is:

$$ \angle(r_s) -  \angle(r_p) $$

</section>

### Graphs for phase

$n_1 =$ <script input="range" step="0.1" min="1" max="4" value="2.5"  output="n1">@input</script>,
$n_2 =$ <script input="range" step="0.1" min="1" max="4" value="1.5"  output="n2">@input</script>

<script run-once modify="false" style="display: inline-block; width: 100%">

function round3(x) {
	return Math.round(x*1000)/1000
}

function getBrewsterDeg() {
	return Math.atan(@input(`n2`) / @input(`n1`))* 180 / Math.PI
}

function calcCoeff(thetaInDeg,type){
    // type 0=rs, 1=rp
    var ti = thetaInDeg * Math.PI/180
    var alpha = Math.pow(@input(`n2`)/@input(`n1`),2) - Math.pow(Math.sin(ti),2)
    // rs total internal reflection
    if (@input(`n1`) == @input(`n2`)) {return 0.0}
    if ((type == 0) && (alpha < 0)) {	
	return Math.atan2(-2*Math.cos(ti) * Math.sqrt(-alpha),Math.pow(Math.cos(ti),2)+alpha)/Math.PI
    }
    if ((type == 1) && (alpha < 0)) {
	var imPart = -2*Math.cos(ti) * Math.sqrt(-alpha)
	var realPart = Math.pow(@input(`n2`)/@input(`n1`),2)*Math.pow(Math.cos(ti),2) + Math.pow(@input(`n1`)/@input(`n2`),2)*alpha
	    return Math.atan2(imPart,realPart)/Math.PI
    }
    
    var to = Math.asin(@input(`n1`)/@input(`n2`) * Math.sin(ti))
    if (type == 0) {
	var rs=(@input(`n1`)*Math.cos(ti)-@input(`n2`)*Math.cos(to)) / (@input(`n1`)*Math.cos(ti)+@input(`n2`)*Math.cos(to))
	if (rs < 0) {return 1}
	else {return 0}
    }
    if (type == 1) {
	var rp = (@input(`n2`)*Math.cos(ti)-@input(`n1`)*Math.cos(to)) / (@input(`n2`)*Math.cos(ti)+@input(`n1`)*Math.cos(to))
	if (rp < 0) {return 1}
	else {return 0}
    }
    return 0.5;
}

function generateAngles() {
    let data = [];
    for (let theta = 0; theta <= 90; theta += 0.25) {data.push(theta);}
    return data;
}

var angles = generateAngles()
var rsData = angles.map( (a) => [a, round3(calcCoeff(a,0))])
var rpData = angles.map( (a) => [a, round3(calcCoeff(a,1))])
var rdiffData = angles.map( (a) => [a, round3(calcCoeff(a,0) - calcCoeff(a,1))])

function makeTitle() {
	if (@input(`n1`) > @input(`n2`))
	{ return '(internal reflection)' } 
	else { return '(external reflection)' }
}


let option = {
    animation: false,
    title: { text: 'Phase shift ' +  makeTitle() },
    legend: {
		right: '10%',
		data: [ 
			{name: 'r⊥'},
			{name: 'r∥'},
			{name: 'r⊥-r∥'}
		],
		selected: {
			'r⊥-r∥': @input(`n1`) > @input(`n2`),
		},
    },
    tooltip: { trigger: 'axis'  },
    xAxis: {min: 0, max: 90, name: ' θi / (°)',nameLocation: 'end'},
    yAxis: {min: -1, max: 1, name: 'phase shift / (rad/π)',nameLocation: 'end'},
    series: [
        {
            name: 'r⊥',
			type: 'line',
            showSymbol: false,
            data: rsData,
        },
        {
            name:  'r∥',
			type: 'line',
            showSymbol: false,
            data: rpData,
			markPoint: {
				data: [
					{ 
			name: 'Brewster',
			value: 'Brewster',
			coord: [getBrewsterDeg(),0],
			symbol: 'circle',
			label: {fontWeight: 'bold', position: 'top', fontSize: 14},
			symbolSize: 15,
			itemStyle: {opacity: 0.5},
		    }],
	    }
        },
        {
            name: 'r⊥-r∥',
			type: 'line',
            showSymbol: false,
            data: rdiffData,
        },

    ],
}
"HTML: <lia-chart option='" + JSON.stringify(option) + "'></lia-chart>"
</script>


## Polarisation change


For light which has **TE and TM** components, the polarisation will be affected. The following discussion is about the  general case of elliptical light with a major and minor axis. Linearly polarised light corresponds to an ellipse with a minor axis amplitude of zero, while for circular polarised light, the amplitude of major and minor axis are identical. 

The following effects can be observed:

- **Difference between $r_s$ and $r_p$ (or $t_s$ and $t_p$)**: Rotation of the major axis 
- **Phasejumps of $\pi$ for external reflection**: Handedness of the rotation will change and orientation of major axis will be mirrored at normal to plane of incidence
- **Brewster angle**: Reflected light is completely s-polarised. 
- **Total internal reflection**: Reflection corresponds to retardation plate with retardation according to phase difference between $r_s$ and $r_p$.

> Light which is either completely TE or completely TM polarised will not change its polarisation. 

### Transmission

- **Perpendicular incidence**: $|t_p| = |t_s|$. There is no change of polarisation but a change in amplitude. The decrease in amplitude depends on the difference in refractive indices. Large difference in indices will result in a strong reflection.
- **Non perpendicular incidence**: $|t_p| > |t_s|$. The difference in transmission coefficients will result in a change of polarisation. The change depends on the incident polarisation, the refractive indices, and the incident angle. The major axis of the polarisation will rotate towards the plane of incidence.

### Reflection

- **Perpendicular incidence**: The rotation direction (in respect to the propagation direction) of elliptical polarised light will change. Light with circular right polarisation will become light with circular left polarisation.
- For $\Theta_i$ < $\Theta_B$ several effects will happen:

  - Handedness (rotation direction) changes like for perpendicular incidence
  - major axis is mirrored at normal to plane of incidence
  - $r_p$ < $r_s$: Rotation of the major axis of the polarisation ellipse away from the plane of incidence
- $\Theta_B$: Reflected light is completely s-polarised (TE).
- $\Theta_i > \Theta_B$: 

  - external reflection or non total internal reflection ($\Theta_i < \Theta_c$): In contrast to $\Theta_i$ < $\Theta_B$, only the major axis will be rotated away from the plane of incidence. Handedness does not change.

- **Total internal reflection**: Reflection corresponds to retardation plate with retardation according to phase difference between $r_s$ and $r_p$.


### Graphs for polarisation

- Dashed line shows orientation of major axis of polarisation


**Material and geometry:**

$n_1 =$ <script input="range" step="0.1" min="1" max="4" value="1.0"  output="n1">@input</script>,
$n_2 =$ <script input="range" step="0.1" min="1" max="4" value="1.5"  output="n2">@input</script>,
$\Theta_i =$ <script input="range" step="0" min="5" max="90" value="45"  output="thetaI">@input</script>,

**Input polarisation:**

$E_{si} =$ <script input="range" step="0.1" min="0" max="1" value="0.7"  output="Esi">@input</script>,
$\varphi_{si} (^\circ) =$ <script input="range" step="15" min="0" max="360" value="60"  output="Psi">@input</script>,
$E_{pi} =$ <script input="range" step="0.1" min="0" max="1" value="1"  output="Epi">@input</script>,
$\varphi_{pi} (^\circ) =$ <script input="range" step="15" min="0" max="360" value="0"  output="Ppi">@input</script>,


<script run-once modify="false" style="display: inline-block; width: 550px; height: 600px">

function round3(x) {
	return Math.round(x*1000)/1000
}

function getBrewsterDeg() {
	return Math.atan(@input(`n2`) / @input(`n1`))* 180 / Math.PI
}

function calcAmpl(type){
// type 0=rs, 1=rp, 2=ts, 3=tp
	var ti = @input(`thetaI`) * Math.PI/180
	var arg = @input(`n1`)/@input(`n2`) * Math.sin(ti)
	if ((type < 2) && ((arg < -1) || (arg > 1))) {return 1.0}
	if ((type > 1) && ((arg < -1) || (arg > 1))) {return 0.0}
	var to = Math.asin(arg)
    if (type == 0) {return Math.abs((@input(`n1`)*Math.cos(ti)-@input(`n2`)*Math.cos(to)) / (@input(`n1`)*Math.cos(ti)+@input(`n2`)*Math.cos(to)))}
    if (type == 1) {return Math.abs((@input(`n2`)*Math.cos(ti)-@input(`n1`)*Math.cos(to)) / (@input(`n2`)*Math.cos(ti)+@input(`n1`)*Math.cos(to)))}
	if (type == 2) {return (2* @input(`n1`)*Math.cos(ti)) / (@input(`n1`)*Math.cos(ti)+@input(`n2`)*Math.cos(to))}
 	if (type == 3) {return (2* @input(`n1`)*Math.cos(ti)) / (@input(`n2`)*Math.cos(ti)+@input(`n1`)*Math.cos(to))}
	return 0.0
}

function calcPhase(type){
    // type 0=rs, 1=rp
    var ti = @input(`thetaI`) * Math.PI/180
    var alpha = Math.pow(@input(`n2`)/@input(`n1`),2) - Math.pow(Math.sin(ti),2)
    // rs total internal reflection
    if (@input(`n1`) == @input(`n2`)) {return 0.0}
    if ((type == 0) && (alpha < 0)) {	
	return Math.atan2(-2*Math.cos(ti) * Math.sqrt(-alpha),Math.pow(Math.cos(ti),2)+alpha)
    }
    if ((type == 1) && (alpha < 0)) {
	var imPart = -2*Math.cos(ti) * Math.sqrt(-alpha)
	var realPart = Math.pow(@input(`n2`)/@input(`n1`),2)*Math.pow(Math.cos(ti),2) + Math.pow(@input(`n1`)/@input(`n2`),2)*alpha
	    return Math.atan2(imPart,realPart)
    }
    
    var to = Math.asin(@input(`n1`)/@input(`n2`) * Math.sin(ti))
    if (type == 0) {
	var rs=(@input(`n1`)*Math.cos(ti)-@input(`n2`)*Math.cos(to)) / (@input(`n1`)*Math.cos(ti)+@input(`n2`)*Math.cos(to))
	if (rs < 0) {return Math.PI}
	else {return 0}
    }
    if (type == 1) {
	var rp = (@input(`n2`)*Math.cos(ti)-@input(`n1`)*Math.cos(to)) / (@input(`n2`)*Math.cos(ti)+@input(`n1`)*Math.cos(to))
	if (rp < 0) {return Math.PI}
	else {return 0}
    }
    if (type > 1) { return 0.0}
}

function generateAngles() {
    let data = [];
    for (let theta = 0; theta <= 2*Math.PI; theta += 0.03) {data.push(theta);}
    return data;
}

var angles = generateAngles()

var EiData = angles.map(
    (a) =>
    [@input(`Epi`) * Math.cos(a + @input(`Ppi`)*Math.PI/180),
     @input(`Esi`) * Math.sin(a + @input(`Psi`)*Math.PI/180 )]
)

var ErData = angles.map(
    (a) =>
    [@input(`Epi`) * calcAmpl(1)* Math.cos(a+ @input(`Ppi`)*Math.PI/180 + calcPhase(1)),
     @input(`Esi`) * calcAmpl(0)* Math.sin(a+ @input(`Psi`)*Math.PI/180 + calcPhase(0))]
)

var EtData = angles.map(
    (a) =>
    [@input(`Epi`) * calcAmpl(3)* Math.cos(a+ @input(`Ppi`)*Math.PI/180 + calcPhase(3)),
     @input(`Esi`) * calcAmpl(2)* Math.sin(a+ @input(`Psi`)*Math.PI/180 + calcPhase(2))]
)

function getMajorAxis(Ei) {
	var oldmax = 0;
	var newmax = 0;
	var angle = 0;
	for (let ind = 0; ind < Ei.length; ind++){
		newmax = Math.sqrt(Ei[ind][0]*Ei[ind][0] + Ei[ind][1]*Ei[ind][1])
		if (newmax > oldmax) {
			oldmax = newmax;
			angle = Math.atan(Ei[ind][1]/Ei[ind][0])
			}
	}
    return [[-Math.cos(angle),-Math.sin(angle)],[Math.cos(angle),Math.sin(angle)]];
}

var internal = (@input(`n1`) > @input(`n2`));

function makeTitle() {
    if (internal) {
	if (@input(`thetaI`)*Math.PI/180 > Math.asin(@input(`n2`)/@input(`n1`))) {
	    return 'total internal reflection';
	}
	else {
	    return 'internal reflection';
	}
    }
    else {
	return 'external reflection';
    }
}


let option = {
    animation: false,
    legend: {
	top: '5%',
	itemHeight: 0,
	itemWidth: 30,
	data: [ 
	    {name: 'Ei'},
	    {name: 'Ei axis', width: 50},
	    {name: 'Er'},
	    {name: 'Er axis'},
	    {name: 'Et'},
	    {name: 'Et axis'},	    
	],
    },
    xAxis: [
	{min: -2, max: 2, axisLabel: {show: true}, name: 'Ep'},
    ],
    yAxis: [
	{gridIndex: 0, min: -2, max: 2, axisLabel: {show: false}, name: 'Es', nameLocation: 'start', nameTextStyle: {padding: 5}},
    ],
    title: {text: makeTitle()},
    color: ['#5470c6','#5470c6', '#91cc75','#91cc75', '#fac858','#fac858'],
    dataZoom: [
	{type: 'inside', xAxisIndex: 0, startValue: -1.2, endValue: 1.2},
	{type: 'inside', yAxisIndex: 0, startValue: -1.2, endValue: 1.2}
    ],
    series: [
        {
	    type: 'line',
            name: 'Ei',
	    showSymbol: false,
            data: EiData,
	    markLine: {
		symbol: ['none', 'arrow'],
		data: [
		    [ {coord: [EiData[10][0] , EiData[10][1]]}, {coord: [EiData[15][0] , EiData[15][1]]}],
		    [ {coord: [EiData[110][0] , EiData[110][1]]}, {coord: [EiData[115][0] , EiData[115][1]]}],
		],
	    }

        },
	{
	    type: 'line',
	    name: 'Ei axis',
	    showSymbol: false,
	    data: getMajorAxis(EiData),
	    lineStyle: {width: 1.5, type: 'dashed'}
	},
	{
	    type: 'line',
            name: 'Er',
	    showSymbol: false,
            data: ErData,
	    markLine: {
		symbol: ['none', 'arrow'],
		data: [
		    [ {coord: [ErData[10][0] , ErData[10][1]]}, {coord: [ErData[15][0] , ErData[15][1]]}],
		    [ {coord: [ErData[110][0] , ErData[110][1]]}, {coord: [ErData[115][0] , ErData[115][1]]}],
		],
	    }

        },
	{
	    type: 'line',
	    name: 'Er axis',
	    showSymbol: false,
	    data: getMajorAxis(ErData),
	    lineStyle: {width: 1.5, type: 'dashed'}
	},
	{
	    type: 'line',
            name: 'Et',
	    showSymbol: false,
	    label: {show: true, formatter: '{a}', position: 'top'},
            data: EtData,
	    markLine: {
		symbol: ['none', 'arrow'],
		data: [
		    [ {coord: [EtData[10][0] , EtData[10][1]]}, {coord: [EtData[15][0] , EtData[15][1]]}],
		    [ {coord: [EtData[110][0] , EtData[110][1]]}, {coord: [EtData[115][0] , EtData[115][1]]}],
		],
	    }
        },
	{
	    type: 'line',
	    name: 'Et axis',
	    showSymbol: false,
	    data: getMajorAxis(EtData),
		    lineStyle: {width: 1.5, type: 'dashed'}
	},
    ],
};

"HTML: <lia-chart style='height: 100%' option='" + JSON.stringify(option) + "'></lia-chart>"
</script>



# Quiz

{{0}}
<section>
Linear polarisation stays linear ...

- [[ ]] only for s- or p-polarised light
- [[x]] unless total internal reflection occurs
- [[ ]] for internal reflection
- [[x]] for external reflection
- [[?]] You can play around with the [polarisation graph](#Graphs-for-polarisation) to check
</section>

{{1}}
<section>
Circularly polarised light changes handedness ...

- [[ ]] for internal reflection
- [[ ]] for external reflection
- [[ ]] for $\Theta_i > \Theta_B$
- [[ ]] for $\Theta_i = \Theta_B$
- [[x]] for $\Theta_B > \Theta_i$
</section>

{{2}}
<section>
How to use reflections at an glass-air interface to convert linearly polarised light to circularly polarised light?

- [[ ]] Two changes of the handedness have the desired effect
- [[X]] A minimum of two total internal reflections are necessary
- [[ ]] Not possible at all
- [[ ]] Any reflection between $\Theta_B$ and $\Theta_c$ will work
- [[?]] Is there any device which can convert linear to circular polarisation?
- [[?]] Check the [phase graph](#Graphs-for-phase) to get an idea about the amount of retardation
***
- The maximum retardation from a single total reflection is approximately $\pi/4$ as can be seen in the phase graph. With two total internal reflections you can get a retardation of $\pi/2$ which will transform linearly polarised light into circularly polarised light. The glass element which does that is called a Fresnel rhomb.
*** 
</section>

{{3}}
<section>
Which of the following statement(s) about the Brewster angle is/are true?

- [[X]] For external reflection the Brewster angle is larger than $45^\circ$
- [[X]] A Brewster angle of approximately $56^\circ$ can be observed at typical windows
- [[ ]] The amount of reflected light at the Brewster angle is independent from the refractive index difference
- [[X]] There is always as Brewster angle, for external as well as internal reflection
</section>

