http://lorindo.com/aproveitando-o-cache-do-navegador/


<h1>Apagar Cache Do Navegador</h1>
?php 
\theader("Pragma: no-cache");
header("Expires: Mon, 26 Jul 1997 05:00:00 GMT");
header("Last-Modified: " . gmdate("D, d M Y H:i:s") . " GMT");
header("Cache-Control: no-cache, cachehack=".time());
header("Cache-Control: no-store, must-revalidate");
header("Cache-Control: post-check=-1, pre-check=-1", false); 
?
http://jacksonca.besaba.com/
<img src="http://jacksonca.besaba.com/1.jpg">