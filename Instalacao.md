
# Instruções de instalação

## Requisitos

 - QGIS versão LTR (preferencialmente).
 - Conexão com Internet (para instalar e usar).
 - Uma conta ativa no Google Earth Engine. Se você não tem uma, inscreva-se aqui: https://earthengine.google.com/signup/.

Antes da instalação do plugin é necessário obter a [API Python EE](https://pypi.org/project/earthengine-api/) e realizar o processo de autenticação. Os procedimentos para instalação são diferentes no Windows e Linux:

### Windows

1. Abra o OSGeo4W Shell. Normalmente ele está disponível como um atalho no Desktop e também no Menu Iniciar:

![Menu Iniciar](https://user-images.githubusercontent.com/33760784/197525071-12905d65-5142-4389-b99a-27f59213197c.png)

2. Na janela do OSGeo4W Shell, execute o comando `python -m pip install --upgrade pip`: 

![Upgrade pip](https://user-images.githubusercontent.com/33760784/197525664-a5da075c-465a-44e5-b6ed-65bb8257ba7d.png)

3. Após a atualização do módulo pip, execute o comando `python -m pip install earthengine-api --user` para instalar a API. O download e instalação dos módulos necessários pode levar algum tempo:

![Earth Engine API](https://user-images.githubusercontent.com/33760784/197526716-01670bfd-8521-439a-a59a-69bf258d4f4c.png)

4. Para autenticação no Google Earth Engine execute o comando `python` na janela do OSGeo4W Shell e a seguinte sequência de comandos após o prompt `>>>`:

```
>>> import ee
>>> ee.Authenticate(auth_mode='notebook')
```

5. Não esquecer de teclar **[ENTER]** após o término de cada linha. A janela do OSGeo4W Shell terá a seguinte aparência:

![Python](https://user-images.githubusercontent.com/33760784/197537287-d0b0b8de-e8f6-41c7-9052-6c3a0c9b1461.png)

6. Ao executar o comando de autenticação, uma nova janela ou aba do navegador internet será aberta para geração de um token: 

![GEE](https://user-images.githubusercontent.com/33760784/197560393-405c9c9b-6478-44e9-b0e8-8216d0c4b6e4.png)

7. Se necessário, crie um novo projeto em "CHOOSE PROJECT". Concorde com os termos de uso e tecle em "GENERATE TOKEN". Escolha a conta ativa no Google Earth Engine e siga as instruções. 

8. Confirme que a aplicação é confiável. Será exibida uma tela com um código de confirmação. Copie o código:

![Token](https://user-images.githubusercontent.com/33760784/197560037-7d7086f7-5258-4fff-a0b0-b278248e60ec.png)

9. Na janela do OSGeo4W Shell posicione o cursor após "Enter verification code:" e pressione as teclas **[CTRL+V]** para colar o código. Após pressione **[ENTER]**:

![Code](https://user-images.githubusercontent.com/33760784/197552762-23796378-e80d-48e8-bcca-06d5ac752cf8.png)

10. A mensagem `Successfully saved authorization token` será exibida. Digite `>>> exit()` e feche a janela do OSGeo4W Shell.

11. O processo de instalação e autenticação foram finalizados. 
A autenticação é válida por uma semana, após esse período será necessário repetir os passos 4-10 para realizar uma nova autenticação.  

### Linux



* Vá para **Complementos -> Gerenciar e Instalar Complementos... (Plugins -> Manage and Install Plugins...)** e selecione "Google Earth Engine Data Catalog" da lista de plugins e clique no botão "Instalar complemento (Install Plugin)":

![qgis_gee_datacatalog](https://user-images.githubusercontent.com/33760784/168839542-a2e9407f-0cc9-4278-969c-d51aee5dbd35.png)

* Ao finalizar a instalação ele estará disponível na barra de menus em "Complementos (Plugins)":

![plugins](https://user-images.githubusercontent.com/33760784/168839451-4ff7042b-afca-4f3f-8e33-9b542f0d05cc.png)
)