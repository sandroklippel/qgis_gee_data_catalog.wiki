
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

* Na sequência, ainda na janela do OSGeo4W Shell, execute o comando `python -m pip install --upgrade pip`. Após a atualização do módulo pip, execute o comando `python -m pip install earthengine-api` para instalar a API. O download e instalação dos módulos necessários pode levar algum tempo. Ao finalizar será apresentada uma tela como abaixo:

![All Installed](img/all_installed.png)

* Para autenticação no Google Earth Engine execute o comando `earthengine authenticate --auth_mode=paste`. Uma janela do navegador internet padrão será aberta solicitando logar com uma conta do Google. Após fazer login copie o código apresentado e cole-o na janela do OSGeo4W Shell como no exemplo abaixo:

![Authenticate](img/authenticate.png)


Finalmente, instale o plugin Google Earth Engine Data Catalog.

* Vá para **Complementos -> Gerenciar e Instalar Complementos... (Plugins -> Manage and Install Plugins...)** e selecione "Google Earth Engine Data Catalog" da lista de plugins e clique no botão "Instalar complemento (Install Plugin)":

![plugins](https://user-images.githubusercontent.com/33760784/168838275-e0e63ac2-8551-41ba-b430-1755e83413ca.png)

* Ao finalizar a instalação ele estará disponível na barra de menus em "Complementos (Plugins)":

![plugins](https://user-images.githubusercontent.com/33760784/168837948-8ee5fb00-4ba1-4215-a7eb-c167fc1855b3.png)

)