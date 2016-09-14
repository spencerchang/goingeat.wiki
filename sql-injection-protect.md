$_GET = securehtmlspecialchars(getSecureParameter($_GET));
$_POST = securehtmlspecialchars(getSecureParameter($_POST));

function  securehtmlspecialchars( $string ){   
   $input = array('&', '\'', '\"','<','>','(',')',';','=');
   $replace = array('&amp;', '&#039;', '&quot;','&lt;','&gt;','&#40;','&#41','&#59','&#61');
      
   return str_replace($input, $replace,$string) ;
}

function getSecureParameter($string){
    $input = array("..", "%00", '\'', '<', '>', ';', '|', 'null', 'nul', 'NULL', 'NUL', '%', '(', ')', "!", "__", "--", ' and ', ' or ', 'document.');
    return str_replace($input, '', $string);
}

