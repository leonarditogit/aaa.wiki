Welcome to the aaa wiki!
<?php
// Hello Php World 2019/03/27
?>
<!DOCTYPE html>
<html lang="en">
<head>
<title>Leonardito.com,All included hotels,travel caribbean,mexico,D.R.,cuba,poland</title>
<meta name="description" content="Leonardito.com,All included hotels,travel caribbean,mexico,D.R.,cuba,poland" />
<meta name="keywords" content="Leonardito.com,All included hotels,travel caribbean,mexico,D.R.,cuba,poland" />
<!--  created 1996-10-10 -->

<meta charset="utf-8" />
<link rel="shortcut icon" href="../favicon.ico" />
<script src="../swfobject.js"></script>
<meta name="author" content="leonardito" />
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1" /> 
<meta name="google-site-verification" content="pPmHvDl3L5VpHbxa1F7NznccyZRH2Kx3QYLkkYjh0-g" />

<script type="text/javascript">
tday=new Array("Sunday","Monday","Tuesday","Wednesday","Thursday","Friday","Saturday");
tmonth=new Array("January","February","March","April","May","June","July","August","September","October","November","December");

function GetClock(){
var d=new Date();
var nday=d.getDay(),nmonth=d.getMonth(),ndate=d.getDate(),nyear=d.getYear();
if(nyear<1000) nyear+=1900;
var nhour=d.getHours(),nmin=d.getMinutes(),nsec=d.getSeconds();
if(nmin<=9) nmin="0"+nmin
if(nsec<=9) nsec="0"+nsec;

document.getElementById('clockbox').innerHTML=""+tday[nday]+", "+tmonth[nmonth]+" "+ndate+", "+nyear+" "+nhour+":"+nmin+":"+nsec+"";
}

window.onload=function(){
GetClock();
setInterval(GetClock,1000);
}
</script>

<!--   cominclvacfiles  -->
<? include("../cominclvacfiles.php"); ?>
<br>
<!-- fourth main part specific to site -->

<img src="ip.php"><br>
<?php
$ip=@$REMOTE_ADDR;
echo "<b> $ip</b>";?>
<div class="col1">
<h2>What time is it ?</h2>
<pre>it's</pre>
<div id="clockbox"></div>
<br>
<a href="http://leonardito.com/polandn/polandhistory.php">Short History of Poland</a><br>
<br>
</div>
<br>
<!--
note: ip is in program ip.php
<img src="/miscn/ip.php">-->
<!--  <hr width="45%">-->
<!--
<onmouseover="show('theImage5')" onmouseout="hide('theImage5')">
<a href="/polandn/lotniczy.php">-->
<!--
<img style="display:none" id="theImage5" src="szybow.gif" width="170" height="120" alt="lot"></a><br>-->
<!--<a href="http://leonardito.com/polandn/lotniczy.php">D A W N Y ... L O T N I C Z Y</a><br>-->
<!--<img src="szybow.gif"width="170"height="120"alt="szybow"><br>-->

<a href="/polandn/lotniczy.php">
						   <img src="szybow.gif" width="170" height="110" alt="br109l"
						   onmouseover="this.src='mig29-1x.jpg'"
						   onmouseout="this.src='szybow.gif'"><br>
Dawny Wydzial L O T N I C Z Y</a><br>
<br>
<br>
<a href="http://www.meil.pw.edu.pl/">Wydział Mechaniczny Energetyki i Lotnictwa</a><br>
<a href="https://www.pw.edu.pl/">Politechnika Warszawska</a><br>
<a href="http://www.uw.edu.pl/">Universyted Warszawski</a><br>
<br>
<a href="http://www.zw.com.pl/">Zycie Warszawy</a><br>
<a href="https://www.rp.pl/">Rzeczpospolita</a><br>
<!--<a href="http://wp.cnt.pl">Wirtualna Polska</a><br>-->
<br>
<a href="http://open.fm/player/">open.fm</a><br>
<a href="https://www.wakacje.pl/forum/na-kazdy-temat-ii">Wakacje-Forum</a><br>
<br>
<a href="/guestn/guestlink.php">Guest Links</a><br>
<br>
<a href="/spasongsn/unknownbeach.php"><img src="/esm02page.jpg" width="300" height="50" alt="esm02page"><br>
and N O W<br>
do you know your B E A C H E S in Caribbean,<br>
click above and check.</a><br>
<!--
<a href="http://www.geocities.com/lcupryk/">
<img src="option1.gif"alt="option1"></a><br>-->
<!-- coutry and code removed because the ip2 table is gone
see pollinkwithvisitors-->
<br>
.<br>
<audio style="width:240px;height:30px;" controls="controls" preload="auto" controlsList="nodownload" autoplay>
<source src="/mymusiclyrics/PiratesOfTheCaribbeanJarrodRadnich.mp3" type="audio/mpeg">
Your browser does not support the audio element.</audio><br>
<br>
</div> <!-- end #container -->
</div> <!-- end #content -->
<div id="footer">

</div> <!-- end #footer -->
</div> <!-- End #wrapper -->
</body></html>