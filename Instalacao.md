
# Instruções de instalação

## Requisitos

 - QGIS versão 3.10 or superior
 - Conexão com Internet (para instalar e usar)
 - Uma conta ativa no Google Earth Engine. Se você não tem uma, inscreva-se aqui: https://earthengine.google.com/signup/.

## Passos

A forma mais simples de fazê-lo funcionar é primeiro instalar o [Plugin Google Earth Engine](https://plugins.qgis.org/plugins/ee_plugin/). Alternativamente, pode-se instalar a [API Python EE](https://pypi.org/project/earthengine-api/) e pular diretamente para o passo 3. Entretanto, será necessário realizar o processo de autenticação manualmente.

1. Vá para **Complementos -> Gerenciar e Instalar Complementos... (Plugins -> Manage and Install Plugins...)** selecione "Google Earth Engine" e clique no botão "Instalar complemento (Install Plugin)":

![Install GEE Plugin](img/install_geeplugin.png)

2. Pode levar algum tempo para completar a instalação. Uma vez terminada, o navegador internet abrirá automaticamente e solicitará que você faça autenticação com uma conta do Google. Siga as instruções. Copie o código apresentado e cole-o em uma janela como a abaixo:

![Authenticate](img/authenticate.png)

3. Finalmente, instale o plugin Google Earth Engine Data Catalog. 
<!-- 4. Certifique-se de que a opção "Mostrar também os complementos experimentais (Show also experimental plugins)" em "Opções (Settings) está habilitada": -->

<!-- ![Option experimental plugins](img/showalso.png) -->

4. Selecione "Google Earth Engine Data Catalog" da lista de plugins e clique no botão "Instalar complemento (Install Plugin)":

![Install GEE Data](img/install_geedata.png)

5. Feito! Acesse na barra de menus em "Complementos (Plugins)":

![Plugins menu](img/pluginmenu.png)