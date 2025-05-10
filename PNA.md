## Custos

### Esforço (em horas) = 22 PUC * 20 horas = 440 horas​

### Dias Trabalhados = 440 horas / (3 pessoas * 8 horas/dia) = 19 dias​

### Dias Trabalhados + Riscos = 19 dias + 20% = 23 dias​

### Custo Total: ​
### 23 dias * 8 horas * 3 recursos * R$70 = R$ 38.640​

## Estimativa PUC
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/UNIFVI~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/UNIFVI~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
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
	{color:#1F2328;
	font-size:12.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl66
	{color:#1F2328;
	font-size:12.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;
	padding-left:9px;
	mso-char-indent-count:1;}
.xl67
	{color:#1F2328;
	font-size:12.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl68
	{color:#1F2328;
	font-size:12.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;
	padding-left:9px;
	mso-char-indent-count:1;}
.xl69
	{border:.5pt solid windowtext;}
.xl70
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Caso   De uso | Integração | Regras de   negócio | Número de   entidades | CRUD | Total de PNAs | Coeficiente | PA | DA | PUC
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
UC-01   Cadastrar Denúncia | 3- Complexa.   O usuário terá uma GUI para poder preencher o formulário de cadastro de   denúncia | 2   - Duas regras "Apenas usuários devidamente cadastrado poderão criar   denúncias" "Apenas denúncias prioritárias serão inseridas na fila   prioritária" | 3-   3 entidades. Usuário comum Usuário prefeitura Denúncia | 2-   Criar O sistema deve criar a denúncia no banco de dados | 10 | 1 | 10 | 18 | 5
UC-02   Fazer upload de foto/vídeo | 1- Simples   Deve se conectar na API da câmera do celular do usuário, para ele poder tirar   fotos e gravar vídeos. | 1-   Regra "Apenas usuários devidamente cadastrado poderão criar denúncias | 1   - Denúncia | 2-   Criar A imagem do usuário será inserida no banco de dados | 5 | 1 | 5 | 18 | 2.5
UC-03   Retornar feedback de denúncia | 6- Simples,   Média e complexa O retorno de denúncia será integrado em duas APIs, a do   Google Maps, para facilitar visualização do agente do local da denúncia, e na   API do SP156, que ao finalizar o processo, enviará informações para essa api   (Interação por rede TCP/IP) O agente da prefeitura fará o retorno da denúncia   utilizando uma interface gráfica | 1-   Uma regra "Denúncia deve ser respondida em até 72hrs" | 3   - 4 entidades Usuário prefeitura Usuário comum Denúncia Feedback Denúncia | 3-   Complexa O agente conseguirá criar o feedback da denúncia e também atualizar | 13 | 1 | 13 | 18 | 6.5
UC-04   Extrair relatórios | 3- Simples e   média Será integrada no sistema e devolverá informações por rede (TCP/IP) | 1-   Uma regra "Acesso a API de terceiros  só será realizado após   validação dos dados de acesso" | 2   - 2 entidades Relatório Denúncia | 1-   Ler excluir Ele coletará os dados registrados no nosso banco de de dados e   retornará ao usuário | 7 | 1 | 7 | 18 | 3.5
UC-05   Cadastrar de Alertas | 3 - Simples e   complexa O usuário acessará a interface integrada ao google maps e fará o   cadastro de um novo alerta | 1-   Uma regra "Usar localização de usuário apenas se permitido" | 3   - 3 entidade Alerta Mapa Usuário | 2-   Criar O alerta deverá ser criado e armazenado no banco de dados | 9 | 1 | 9 | 18 | 4.5
  |   |   |   |   |   |   |   | TOTAL | 22



</body>

</html>

***
## Estimativa DA
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/UNIFVI~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/UNIFVI~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">


Dimensão   de infraestrutura de desenvolvimento | Dimensão da equipe | Dimensão da tecnologia | Dimensão de processo | Dimensão de negócio | Total
-- | -- | -- | -- | -- | --
4 | 4 | 4 | 3 | 3 | 18



</body>

</html>
