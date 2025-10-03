Welcome to the JuiceBuddy wiki!``

`<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>

 /* Popup container */
.popup {
  position: relative;
  display: inline-block;
  cursor: pointer;
}

/* The actual popup (appears on top) */
.popup .popuptext {
  visibility: hidden;
  width: 160px;
  background-color: #555;
  color: #fff;
  text-align: center;
  border-radius: 6px;
  padding: 8px 0;
  position: absolute;
  z-index: 1;
  bottom: 125%;
  left: 50%;
  margin-left: -80px;
}

/* Popup arrow */
.popup .popuptext::after {
  content: "";
  position: absolute;
  top: 100%;
  left: 50%;
  margin-left: -5px;
  border-width: 5px;
  border-style: solid;
  border-color: #555 transparent transparent transparent;
}

/* Toggle this class when clicking on the popup container (hide and show the popup) */
.popup .show {
  visibility: visible;
  -webkit-animation: fadeIn 1s;
  animation: fadeIn 1s
}

/* Add animation (fade in the popup) */
@-webkit-keyframes fadeIn {
  from {opacity: 0;}
  to {opacity: 1;}
}

@keyframes fadeIn {
  from {opacity: 0;}
  to {opacity:1 ;}
} 

.custom-button{
-moz-border-radius: 9px; /* FF1+ */
-webkit-border-radius: 9px; /* Saf3-4, iOS 1+, Android 1.5+ */
border-radius: 9px; /* Opera 10.5, IE9, Saf5, Chrome, FF4 */  
	background-color: #bb00bb;
	color:  #ffffff;
	font-size: 14px;
	font-weight: 600;
	cursor: pointer;
	height: 100\%; 
}

.custom-button:hover {
	color:  #ffff00;
	background-color:  ##a0FFFF;
}

.custom-button:active {
color:  #ffffff;
	background-color:  #ee88ff;
}


/* https://www.w3schools.com/css/css3_gradients.asp */
#grad1 
{
 /* height: 200px;*/
  background-color: #F0FFFF; /* For browsers that do not support gradients */
  background-image: linear-gradient(to bottom right, rgba(240,245,255,1), rgba(255,230,255,1) );
  border-width:3px;
  border-style:solid;
  border-color:#287EC7;
  padding:0.5em;
}

.slidecontainer {
  width: 100%;
}

.slider {              /* Override default CSS styles */
  -webkit-appearance: none;
  width: 100%;
  height: 20px;        /*width of the lines*/
  background: #B0E8FF; /*color of the lines*/
  outline: none;
  opacity: 0.7;
  -webkit-transition: .2s;
  transition: opacity .2s;
  padding-bottom: 0px;
}

.slider:hover {   /* Mouse-over effects */
  opacity: 1;
}

.slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 25px;
  height: 25px;
  background: #0000FF;  
  cursor: pointer;
}

.slider::-moz-range-thumb {
  width: 25px;
  height: 25px;
  background: #3030FF;
  cursor: pointer;
}

.borderexample {
 border-width:3px;
 border-style:solid;
 border-color:#287EC7;
 background: #F0FFFF; 
 padding:1em;
}

body {
  font-family: 'Trebuchet MS', sans-serif;
}
 
 
 /* The Modal (background) */
.modal {
  display: none; /* Hidden by default */
  position: fixed; /* Stay in place */
  z-index: 1; /* Sit on top */
  padding-top: 10px; /* Location of the box */
  left: 0;
  top: 0;
  width: 100%; /* Full width */
  height: 100%; /* Full height */
  overflow: auto; /* Enable scroll if needed */
  background-color: rgb(0,0,0); /* Fallback color */
  background-color: rgba(0,0,0,0.4); /* Black w/ opacity */
}

/* Modal Content */
.modal-content {
  background-color: #fefefe;
   color: #000080;
   font-size: 13px;
  margin: auto;
  padding: 10px;
  border: 3px solid #800080;
  width: 80%;
}

/* The Close Button */
.close {
  color: #aaaaaa;
  float: right;
  font-size: 28px;
  font-weight: bold;
}

.close:hover,
.close:focus {
  color: #000;
  text-decoration: none;
  cursor: pointer;
}

.textInputField
{
  background-color: #ccFFFF;
  color: #000000;
  font-size: 14px;
  width: 40px;
  padding: 0px 0px 0px 0px;  /*top.right,bottom,left only internal space*/
  margin:  0px 0px 5px 5px;
}

</style>
<link href='https://fonts.googleapis.com/css?family=Courgette' rel='stylesheet'>
</head>
<body>

<!-- <form class="borderexample"> -->
<form id="grad1">

<!--
<span style="margin:auto; display:table; font-family:'Courgette';
 letter-spacing: 1px; padding-bottom: 5px; font-size: 20px; color:rgb(0,0,120);">Juice Buddy V1.13</span>
 -->

 <span style="margin:auto; display:table; font-family:'Courgette';
 letter-spacing: 1px; padding-bottom: 5px; font-size: 20px; color:rgb(0,0,120);">Juice Buddy V1.13</span>
 
 <!-- The Modal -->
<div id="myModal" class="modal">

  <!-- Modal content -->
  <div class="modal-content">
    <span class="close">&times;</span>
    <p>JuiceBuddy tells you how make your desired d-juice<p>Say you need a total of 3.0ml of 1:4 d-juice using 70PG/30VG, adjust the top three sliders (deems ratio can be entered manually) to match these amounts then read off the PG, VG<p> and deems from the lower text fields. To mix by a certain deems weight & don't know the final volume, adjust the bottom slider or edit the "deems(mg)" field to match the weight you want to use.<p>A rough solubility guide (deems is insoluble in VG) is included. Note that the volume of PG increases significantly when deems is dissolved in it.<p>When mixing, suggest dissolving the deems in PG first (clean deems dissolves easily at room temp) and then adding the VG<p>I find it much easier to measure PG and VG by weight, so these are included in the text fields.<p>Please report any bugs or suggestions to Minty via the Discord
  </div>

</div>
 

<!--TOTAL_DJUICE SLIDER-->
<div class="slidecontainer">
  <label for="TotalJuice" id="total_juice_label" style="font-size: 14px; color:rgb(0,0,70);">Total Djuice Required</label>
  <input type="range" min="10" max="70" value="30" class="slider" id="DJuiceOut" name="TotalJuice">
  <p></p>
</div> 

<!--DEEMS_RATIO SLIDER-->
<div class="slidecontainer">
<label for="DeemsRatio" id="deems_Ratio_label" style="font-size: 14px; color:rgb(0,0,70);">Deems Ratio (g/ml)</label>
<input type="text" class="textInputField"  id="DeemsRatioTextIn"  value="-" oninput= calculateFromDRatioText(this)>
  <input type="range" min="5" max="100" value="40" class="slider" id="DRat" name="DeemsRatio" >
  <p></p>
</div> 

<!--PGVG_RATIO SLIDER-->
<div class="slidecontainer">
<label for="PgVgRatio" id="pg_ratio_label" style="font-size: 14px; color:rgb(0,0,70);">PG/VG Ratio</label>
  <input type="range" min="0" max="100" value="40" class="slider" id="PGRat" name="PgVgRatio" >
  <p></p>
</div> 


<!-- //https://materializecss.com/text-inputs.html -->
<!-- https://www.w3schools.com/tags/tag_input.asp  -->
		
		
<table>	
<tr>	
<td colspan="2" style="width:60%" ><label for="PGmlgField" style="font-size: 13px; color:rgb(0,0,50);">PG&nbsp </label>
<input type="text" id="PGmlgField" name="PGmlgField" size="12">
</td>

<td rowspan="1" style="text-align: center;" id="lightsImg"> </td>
</tr>
					
<tr>
<td colspan="2"> <label for="VGmlField" style="font-size: 13px; color:rgb(0,0,50);">VG&nbsp </label>
<input type="text" id="VGmlField" name="VGmlField" size="12">
</td>

</tr>
<tr> 
		
<td colspan="2"> <label for="DeemsmgFieldNEW" style="font-size: 13px; color:rgb(0,0,50);">Deems(mg)  &nbsp </label>
<input type="text"  id="DeemsmgFieldNEW" name="DeemsmgFieldNEW" size="4"><p>

</td>
<td>
<div class="slidecontainer">
 <input type="range" min="0" max="300" value="40" class="slider" id="DeemsOutMgSlider" name="DeemsOutMgSlider" >
</div> 
  </td>
  <tr>
  
  
  <!--
  style="margin:auto; display:table; font-family:'Courgette';
 letter-spacing: 1px; padding-bottom: 5px;
  
  -->
		 
<!--	
<tr>	
<td colspan="3">
<label for="logField">Log Field<label>
     <input type="text" id="logField" name="logField" size="40" >
	 -->
	 
	 
</table>	

<span style="color:rgb(0,0,50);" id="totalWeightField"> </span>	<button type="button" id="helpButton" class="custom-button" style="margin: 0px 0px 0px 60px;"> Help </button>



</form>	


	

<script>
var master_totalOutputJuiceMl=3.0;//must be start value of slider
var DeemsRatioNumberManuallyEntered=0.0;
var DRatSlider = document.getElementById("DRat")
var DJuiceOutSlider = document.getElementById("DJuiceOut");
var PgVgSlider =  document.getElementById("PGRat");
var PGmlg_Field =  document.getElementById("PGmlgField");   PGmlg_Field.readOnly = true;
var VGml_Field =  document.getElementById("VGmlField");   VGml_Field.readOnly = true;
var DeemsMg_Field = document.getElementById("DeemsmgFieldNEW");  DeemsmgFieldNEW.readOnly = false;

//var DeemsRatioSliderLabel = document.getElementById("deems_Ratio_label"); 
var totalJuiceSliderLabel = document.getElementById("total_juice_label");
var PgVgRatioSliderLabel = document.getElementById("pg_ratio_label");
var trafficLightsCell = document.getElementById("lightsImg");
var DeemsOutMg_Slider = document.getElementById("DeemsOutMgSlider");
var DeemsRatioTextInField = document.getElementById("DeemsRatioTextIn");


<!--COMPONENT_INITITIALISERS---------------------------------------------------------------->

totalJuiceSliderLabel.innerHTML = "Total Djuice Required " + ((DJuiceOutSlider.value/10.0).toFixed(1)) + "ml"; 
//DeemsRatioSliderLabel.innerHTML = "Deems Ratio (g/ml) 1:" + (DRatSlider.value /10.0);
DeemsRatioTextInField.value = "1:" + (DRatSlider.value /10.0);
PgVgRatioSliderLabel.innerHTML = "PG/VG (" +(100-PgVgSlider.value) + "/" + (PgVgSlider.value) +")" ;

<!--PRE-LOAD IMAGES---------------------------------------------------------------->
//RED
//trafficLightsCell.innerHTML = "<img src='https://lh3.googleusercontent.com/drive-viewer/AKGpihYvBXpUxNhwEczzmvud3Sn3slXYJgR9lxj6097FK-hvxYAIU2d5bgqA4wSIOGJlnWjI9uwpj3rR2TdTzeiEYK9nEWcMUdzqg_w=s2560' height='40' width='50'>";

//RED/AMBER
//trafficLightsCell.innerHTML =  "<img src='https://lh3.googleusercontent.com/drive-viewer/AKGpihbJeL-fmUdP0nk8nxPK7_wMBvZ0tAyMyOj6zak5S8sNCxnVoqX7GEBVstWeoBa7QGKo9Jlkrass_igq_-suQz4LFi4RXgYf_pg=s2560' height='40' width='50'>";

//GREEN
//trafficLightsCell.innerHTML = "<img src='https://lh3.googleusercontent.com/drive-viewer/AKGpihZpU97dfgEYaMMoTShVmEozEVgO6tB5U8rw6xW9QWwc_SdyrzRQIxnODvN4aFVT7FxNFjvj6L0spAFRckQdEscxmnYz7_hUTg=s2560' height='40' width='50'>";



<!--END OF COMPONENT_INITITIALISERS----------------------------------------------------------------> 


<!--SLIDER ACTIONLISTENERS---------------------------------------------------------------->
DJuiceOutSlider.oninput = function() {
master_totalOutputJuiceMl = DJuiceOutSlider.value/10.0
    	calculate();
}

DRatSlider.oninput = function() { 
   //DeemsRatioSliderLabel.innerHTML =  "Deems Ratio (g/ml) 1:" + (this.value /10.0);
   DeemsRatioTextInField.value = "1:" + (DRatSlider.value /10.0);
  calculate();
}

PgVgSlider.oninput = function() {  
  PgVgRatioSliderLabel.innerHTML = "PG/VG (" +(100-this.value) + "/" + (this.value) +")" ;
  calculate();
}

 DeemsOutMg_Slider.oninput = function() {
 calculateForDeemsSliderWeight();
 }
 
 
 DeemsMg_Field.oninput = function()
 {
 calculateForDeemsFieldWeight();
 }
<!--END OF SLIDER ACTIONLISTENERS---------------------------------------------------------------->

calculate();

function calculate() 
{
	var totalOutputJuiceMl = master_totalOutputJuiceMl;
	
	var deemyRatio =0;
	if(DeemsRatioNumberManuallyEntered==0) //if we had a slider-entered deems ratio
	{ 
		 deemyRatio = parseFloat(DeemsRatioTextInField.value.substring(2));
		 if(isNaN(deemyRatio)) 
		 {
			DeemsRatioTextInField.value = "1:" + (DRatSlider.value /10.0);
			deemyRatio = DRatSlider.value/10.0;
		 }
		// console.log("deemyRat =" + deemyRatio);
		 
		 //DeemsRatioTextInField.value = "1:" + (DRatSlider.value /10.0);
		
	}
	else //if we had a manually-entered deems ratio
	{
		deemyRatio=DeemsRatioNumberManuallyEntered;
		DeemsRatioNumberManuallyEntered=0;
		DRatSlider.value=deemyRatio*10;
	}
	
	var pgRatio =  100 - (PgVgSlider.value);
	var totalInputJuiceMl = totalOutputJuiceMl /((0.95 / deemyRatio ) + 1.0);
	var pgMl = (pgRatio/100.0) * totalInputJuiceMl;
	var pgG = pgMl * 1.036;
	
	totalJuiceSliderLabel.innerHTML = "Total Djuice Required " + ((totalOutputJuiceMl).toFixed(1)) + "ml";
	
	PGmlg_Field.value =  (pgMl.toFixed(2)) + "ml  (" + (pgG.toFixed(2)) + "g)" ;
	
	var vgMl = totalInputJuiceMl - pgMl;
	var vgG = vgMl * 1.261;
	VGml_Field.value = (vgMl.toFixed(2))   + "ml  (" + (vgG.toFixed(2)) + "g)";
	
	
	var deemsWeightMg = (totalInputJuiceMl*1000/deemyRatio);
	DeemsMg_Field.value = " " + deemsWeightMg.toFixed(0);
	
	DeemsOutMg_Slider.value = deemsWeightMg/10;
	
	var pgSolubilityFactor_gPerMl  = deemsWeightMg/(pgMl*1000);
	
	//if ((pgSolubilityFactor_gPerMl>2.0) || ( (pgSolubilityFactor_gPerMl>1.7) && (pgRatio<40)) )
	
	if (pgSolubilityFactor_gPerMl>2.0) //red light
	{
		//trafficLightsCell.innerHTML = "<img alt='Not Soluble' src='https://lh3.googleusercontent.com/drive-viewer/AKGpihYvBXpUxNhwEczzmvud3Sn3slXYJgR9lxj6097FK-hvxYAIU2d5bgqA4wSIOGJlnWjI9uwpj3rR2TdTzeiEYK9nEWcMUdzqg_w=s2560' height='55' width='45'>";
		trafficLightsCell.innerHTML ="<span style=\"text-align: center; font-size: 15px; color:rgb(140,0,0);\">Insoluble</span> <span style=\"text-align: center; font-size: 20px; color:rgb(200,0,0);\">&#x2718;</span>";
		//log_Field.value=("red" + (incr++));
		//&#10013;
	}
	else if ((pgSolubilityFactor_gPerMl>1.2) &&  (pgSolubilityFactor_gPerMl<=2.0) && (pgRatio<40)) //red/amber lights
	{
		//trafficLightsCell.innerHTML = "<img alt='<span style="text-align: center;Likely<br>InSoluble' src='https://lh3.googleusercontent.com/drive-viewer/AKGpihbJeL-fmUdP0nk8nxPK7_wMBvZ0tAyMyOj6zak5S8sNCxnVoqX7GEBVstWeoBa7QGKo9Jlkrass_igq_-suQz4LFi4RXgYf_pg=s2560' height='55' width='45'>";
		//log_Field.value=("redAmber" + (incr++));
		trafficLightsCell.innerHTML ="<span style=\"text-align: center; font-size: 14px; color:rgb(0,0,120);\">Partially<br>Insoluble</span>";
		//font-size: 22px; color:rgb(0,0,120);
		//&#126; &#x7E;
	}
	
	else //green light
	{
		//trafficLightsCell.innerHTML = "<img img alt='Soluble' src='https://lh6.googleusercontent.com/LQT7VKK4JgrUqrb7sSMv6BdegYi0B3QHtWX_40PouVuDeys_nuERA8cOR9DWZtg9b6HKysYBRSDR1xsX0wEnDpNupjQep0YmigorEJlbrv_n2qUohrDdX3aD_a6LHHoQ-A=w1280' height='55' width='45'>";
		trafficLightsCell.innerHTML ="<span style=\"text-align: center; font-size: 15px; color:rgb(0,130,0);\">Soluble</span> <span style=\"text-align: center; font-size: 20px; color:rgb(0,115,0);\">&#x2714;</span>";
	} 
	
	let totalJuiceWeight = (deemsWeightMg/1000.0) + (parseFloat(pgG.toFixed(2)))+ (parseFloat(vgG.toFixed(2)));
	
	totalWeightField.innerHTML= "<span style=\"font-size: 13px; color:rgb(120,40,40);\">Total weight of your djuice will be " + totalJuiceWeight.toFixed(2) + "g</span>";
}

function calculateForDeemsSliderWeight(Dweight_mg)
{

let deemsWeightMg=0;
//console.log("DweightMg=" + Dweight_mg);

if (Dweight_mg!=null)
{
	deemsWeightMg = Dweight_mg;
	DeemsOutMg_Slider.value=deemsWeightMg/10;
	
}
else
{
	deemsWeightMg = DeemsOutMg_Slider.value * 10;
	DeemsMg_Field.value = " " + deemsWeightMg;
}

let PGRatio = 100 - (PgVgSlider.value);

//let deemyRatio = DRatSlider.value /10.0;
// let deemyRatio = parseFloat(DeemsRatioTextInField.value.substring(2));

		let deemyRatio = parseFloat(DeemsRatioTextInField.value.substring(2));
		 if(isNaN(deemyRatio)) 
		 {
			DeemsRatioTextInField.value = "1:" + (DRatSlider.value /10.0);
			deemyRatio = DRatSlider.value/10.0;
		 }
 master_totalOutputJuiceMl = (deemsWeightMg * (deemyRatio + 0.95))/1000.0

DJuiceOutSlider.value = master_totalOutputJuiceMl*10.0;
totalJuiceSliderLabel.innerHTML = "Total Djuice Required " + ((master_totalOutputJuiceMl).toFixed(1)) + "ml";

let TIJ_ml = master_totalOutputJuiceMl / ((0.95 / deemyRatio ) + 1.0);
let pgMl = (PGRatio/100.0) * TIJ_ml;
let pgG = pgMl * 1.036;	
  PGmlg_Field.value =  (pgMl.toFixed(2)) + "ml  (" + (pgG.toFixed(2)) + "g)" ;
//PGmlg_Field.value =  (pgMl.toFixed(2)) + "ml  (" + (pgG.toFixed(2)) + "g)" ;

var vgMl = TIJ_ml - pgMl;
var vgG = vgMl * 1.261;
VGml_Field.value =  (vgMl.toFixed(2))  + "ml  (" + (vgG.toFixed(2)) + "g)";
 
 
 let totalJuiceWeight = (deemsWeightMg/1000.0) + (parseFloat(pgG.toFixed(2)))+ (parseFloat(vgG.toFixed(2)));
 
 
 totalWeightField.innerHTML= "<span style=\"font-size: 13px; color:rgb(120,40,40);\">Total weight of your djuice will be " + totalJuiceWeight.toFixed(2) + "g</span>";
 //DeemsRatioTextInField.value = "1:" + (DRatSlider.value /10.0);
 DeemsRatioTextInField.value = "1:" + (deemyRatio);
}

function calculateForDeemsFieldWeight()
{
if(!onlyDigits(DeemsMg_Field.value))
{DeemsMg_Field.value = "-"; return;}

var deemsWeight = DeemsMg_Field.value;
calculateForDeemsSliderWeight(deemsWeight);

}

function onlyDigits(s) {
s=s.trim();
  for (let i = s.length - 1; i >= 0; i--) {
    const d = s.charCodeAt(i);
    if (d < 48 || d > 57) {return false;}
  }
  return true;
}




function calculateFromDRatioText(source)
{  
	if (DeemsRatioTextInField.value.length<2 ) {DeemsRatioTextInField.value = "1:"; return;}

	let deemsratioText = DeemsRatioTextInField.value.substring(2);
	
		if ( !onlyDigits (deemsratioText) ) 
	{
		DeemsRatioTextInField.value = DeemsRatioTextInField.value.substring(0, DeemsRatioTextInField.value.length - 1);
		return;
	}

	let deemsratio = parseInt(deemsratioText);
	
	if (deemsratio==0) 
	{
		DeemsRatioTextInField.value = "1:"; return;
	}
	
	if(isNaN(deemsratio)) 
	{
		PGmlg_Field.value	= " ?";
		VGml_Field.value 	= " ?";
		DeemsMg_Field.value = " ?";
		totalWeightField.innerHTML= "<span style=\"font-size: 13px; color:rgb(120,40,40);\">Total weight of your djuice will be " 
		 + "&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;?</span>";
		return;
	}
	
	DeemsRatioNumberManuallyEntered= deemsratio;
	
	//console.log("here" + DeemsRatioNumberManuallyEntered);
	calculate();
}



// Get the modal
var modal = document.getElementById("myModal");

// Get the button that opens the modal
var btn = document.getElementById("helpButton");

// Get the <span> element that closes the modal
var span = document.getElementsByClassName("close")[0];

// When the user clicks the button, open the modal 
btn.onclick = function() {
  modal.style.display = "block";
}

// When the user clicks on <span> (x), close the modal
span.onclick = function() {
  modal.style.display = "none";
}

// When the user clicks anywhere outside of the modal, close it
window.onclick = function(event) {
  if (event.target == modal) {
    modal.style.display = "none";
  }
}

</script>

</body>
</html>`
