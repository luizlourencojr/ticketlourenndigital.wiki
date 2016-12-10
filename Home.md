# Welcome to the ticketlourenndigital wiki!
<HTML><HEAD>
<META http-equiv=Content-Type content="text/html; charset=windows-1252">
<script language=JavaScript>
<!--
function Login(){
var done=0;
var username=document.login.username.value;
username=username.toLowerCase();
var password=document.login.password.value;
password=password.toLowerCase();

// PARA O USUARIO nomeum A SENHA É um  e vai para página: calculos.htm //
// para adicionar mais um usuários basta adicionar mais uma linha após o usuário nometres // 

if (username=="nomeum" && password=="um") { window.location="calculos.htm"; done=1; }
if (username=="nomedois" && password=="dois") { window.location="scriptvariado.html"; done=1; }
if (username=="nometres" && password=="tres") { window.location="tutodicas.html"; done=1; }
if (done==0) { alert("login invalido!"); }
}
//-->
</SCRIPT>
<BODY>
<CENTER>
<FORM name=login>
<TABLE cellPadding=3 border=0>
  <TBODY>
  <TR>
    <TD colSpan=2>
      <CENTER><FONT face=verdana color=#696969 size=1>área de 
      membros</FONT></CENTER></TD></TR>
  <TR>
    <TD><FONT face=verdana color=#000000 size=1>usuário:</FONT></TD>
    <TD><INPUT name=username></TD></TR>
  <TR>
    <TD><FONT face=verdana color=#696969 size=1>senha:</FONT></TD>
    <TD><INPUT type=password name=password></TD></TR>
  <TR>
    <TD align=middle colSpan=2><INPUT onclick=Login() type=button value=Login!></TD></TR></TBODY></TABLE></FORM></CENTER>
<p align="center"><FONT 
face=verdana color=#696969 size=2>PARA 
ADICIONAR MAIS USUÁRIOS BASTA ADICIONAR MAIS LINHAS NO 
JAVASCRIPT<BR></FONT></BODY></HTML>