
# Instruções de instalação

## Requisitos

 - QGIS versão 3.16 (preferencialmente) ou 3.10 (mínimo).
 - Conexão com Internet (para instalar e usar).
 - Uma conta ativa no Google Earth Engine. Se você não tem uma, inscreva-se aqui: https://earthengine.google.com/signup/.

## Passos

Antes da instalação do plugin é necessário obter a [API Python EE](https://pypi.org/project/earthengine-api/) e realizar o processo de autenticação. Os procedimentos para instalação são diferentes no Windows e Linux:

#### Windows

* Abra o OSGeo4W Shell como administrador (É importante executar como administrador). Normalmente ele está disponível como um atalho no Desktop e também no Menu Iniciar:

![OSGeo4W Shell](img/OSGeo4WShell.png)

* Na janela do OSGeo4W Shell execute o comando `call py3_env.bat`:

![call py3env.bat](img/py3env.png)

* Caso `py3_env.bat` não for encontrado ou reconhecido como na janela abaixo, ignore e continue no próximo passo:

![osgeo4wshell_naoencontrado](https://user-images.githubusercontent.com/33760784/168841748-ec260d73-06cb-4bde-9e40-3daf795dd994.png)

* Ainda na janela do OSGeo4W Shell, execute o comando `python -m pip install --upgrade pip`. Após a atualização do módulo pip, execute o comando `python -m pip install earthengine-api` para instalar a API. O download e instalação dos módulos necessários pode levar algum tempo. Ao finalizar será apresentada uma tela como abaixo:

![All Installed](img/all_installed.png)

* Para autenticação no Google Earth Engine execute o comando `earthengine authenticate --auth_mode=paste`. Uma janela do navegador internet padrão será aberta solicitando logar com uma conta do Google. Após fazer login copie o código apresentado e cole-o na janela do OSGeo4W Shell como no exemplo abaixo:

![Authenticate](img/authenticate.png)


Finalmente, instale o plugin Google Earth Engine Data Catalog.

* Vá para **Complementos -> Gerenciar e Instalar Complementos... (Plugins -> Manage and Install Plugins...)** e selecione "Google Earth Engine Data Catalog" da lista de plugins e clique no botão "Instalar complemento (Install Plugin)":

![qgis_gee_datacatalog](https://user-images.githubusercontent.com/33760784/168839542-a2e9407f-0cc9-4278-969c-d51aee5dbd35.png)

* Ao finalizar a instalação ele estará disponível na barra de menus em "Complementos (Plugins)":

![plugins](https://user-images.githubusercontent.com/33760784/168839451-4ff7042b-afca-4f3f-8e33-9b542f0d05cc.png)
)