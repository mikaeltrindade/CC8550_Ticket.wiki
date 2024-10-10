1 Requisitos

As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.

--------------------------------------------------------------------

1.1 Catálogo dos Atores

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/lucas/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/lucas/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.79in .51in .79in .51in;
	mso-header-margin:.31in;
	mso-footer-margin:.31in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
-->

</head>

<body link="#0563C1" vlink="#954F72">


Ator | Descrição
-- | --
Cliente | Usuário da   máquina de vender bilhetes.

</body>

--------------------------------------------------------------------

1.2 Diagrama dos Casos de Uso

![image](https://github.com/user-attachments/assets/403833c7-d1bc-4e11-b8c4-323c05e910de)

--------------------------------------------------------------------

1.3 Especificação dos Casos de Uso

1.3.1 CSU01 – Inserir dinheiro


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/lucas/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/lucas/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.79in .51in .79in .51in;
	mso-header-margin:.31in;
	mso-footer-margin:.31in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl66
	{text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl67
	{text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
-->

</head>

<body link="#0563C1" vlink="#954F72">


Identificador | CSU01
-- | --
Nome | Inserir   dinheiro
Atores | Cliente
Sumário | Uma   quantia de dinheiro é inserida na máquina. É importante ressaltar que essa   quantia sempre é representada por uma única nota de papel-moeda.
Complexidade | Médio
Regras de   Negócio | N/D
Pré-condições | N/D
Pós-condição | O valor   inserido é adicionado ao saldo total disponível.
Pontos de   Inclusão | N/D
Pontos de   Extensão | N/D



</body>

</html>

--------------------------------------------------------------------

![image](https://github.com/user-attachments/assets/12dca38b-3f52-4e94-a806-7fdc61b58132)

--------------------------------------------------------------------

![image](https://github.com/user-attachments/assets/7c5918fa-b5d4-4dea-ad96-81fe3fbec63b)

--------------------------------------------------------------------

1.3.2 CSU02 – Solicitar bilhete

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/lucas/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/lucas/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.79in .51in .79in .51in;
	mso-header-margin:.31in;
	mso-footer-margin:.31in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
-->
</head>

<body link="#0563C1" vlink="#954F72">


Identificador | CSU02
-- | --
Nome | Solicitar   bilhete
Atores | Cliente
Sumário | Um único   bilhete de transporte é impresso
Complexidade | Fácil
Regras de   Negócio | N/D
Pós-condição | Um bilhete é   impresso e seu valor é debitado do saldo disponível.
Pontos de   Inclusão | N/D
Pontos de   Extensão | N/D



</body>

</html>

--------------------------------------------------------------------

![image](https://github.com/user-attachments/assets/132bc665-1d52-4e3f-b452-a1658bce9765)

--------------------------------------------------------------------

![image](https://github.com/user-attachments/assets/49624b51-85a2-4b73-bd42-8ab33f378726)

--------------------------------------------------------------------

1.3.2 CSU03 – Solicitar troco

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/lucas/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/lucas/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.79in .51in .79in .51in;
	mso-header-margin:.31in;
	mso-footer-margin:.31in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
-->
</head>

<body link="#0563C1" vlink="#954F72">


Identificador | CSU03
-- | --
Nome | Solicitar   troco
Sumário | O troco é   devolvido. Vale ressaltar que o troco também é emnota de papel-moeda.
Complexidade | Fácil
Regras de   Negócio | N/D
Pré-condições | Controle
Pós-condição | O valor   inserido é adicionado ao saldo total disponível.
Pontos de   Inclusão | N/D
Pontos de   Extensão | N/D



</body>

</html>


--------------------------------------------------------------------

![image](https://github.com/user-attachments/assets/b3337a12-d0ab-49b2-bdde-1bcaac835944)

--------------------------------------------------------------------
--------------------------------------------------------------------
--------------------------------------------------------------------


1.4 Protótipos

1.4.1 Tela principal

![image](https://github.com/user-attachments/assets/2fb1cf5a-182e-4082-8df4-9409101daf30)

--------------------------------------------------------------------

2 Projeto Orientado a Objetos

2.1 Diagrama de Classes Principal

![image](https://github.com/user-attachments/assets/5ed1e711-97de-4122-be74-2c8a66f192d4)

--------------------------------------------------------------------

2.2 Diagrama de Classes de interação

![image](https://github.com/user-attachments/assets/0203cf29-f9c9-4ea7-b590-09f85097c5bf)

--------------------------------------------------------------------

2.3 Diagrama de Sequência – Inserir dinheiro

![image](https://github.com/user-attachments/assets/86e53a92-2a5d-4afa-8edd-78189bc47570)

--------------------------------------------------------------------

2.4 Diagrama de Sequência – Solicitar bilhete

![image](https://github.com/user-attachments/assets/d9a4db99-7b1e-4577-b677-1a849ca62de4)

--------------------------------------------------------------------

2.5 Diagrama de Sequência – Solicitar troco

![image](https://github.com/user-attachments/assets/1b5f86fa-4b2a-4b6a-94f3-5509f7745f3e)

--------------------------------------------------------------------

Observação: É importante salientar que estes diagramas representam apenas o fluxo principal dos casos
de uso.

--------------------------------------------------------------------







