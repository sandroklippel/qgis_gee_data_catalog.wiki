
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

### Linux (Ubuntu e derivados)

1. Abra o shell do linux, digite os seguintes comandos:
```
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install python3-pip
```
Será necessário informar a senha de superusuário (root) e confirmar teclando **[ENTER]**:

![Install pip](https://user-images.githubusercontent.com/33760784/197587566-fbb0499b-03a7-48c6-a492-0c4721e07ebd.png)

2. Ainda no shell do linux digite `pip3 install earthengine-api --user`:

![EE-api](https://user-images.githubusercontent.com/33760784/197589532-9955fb9c-5466-442f-a69b-2c7739c3f52a.png)

3. Para autenticação no Google Earth Engine execute o comando `python3` no shell e siga as instruções a partir do passo 4 do **Windows**:

![Linux Auth](https://user-images.githubusercontent.com/33760784/197591225-7556aa69-a0f9-4629-90ac-c61ca25941ed.png)

## Instalação do plugin no QGIS (Windows e Linux)

1. Executar "Gerenciar e Instalar Complementos..." no menu Complementos:

![menu](https://user-images.githubusercontent.com/33760784/197593247-5123d22e-54ba-4999-84a1-00eb27eb8968.png)

2. Na barra de busca da janela "Complementos" digite `earth engine`. Selecione o complemento "Google Earth Engine Data Catalog" e em seguida clique em "Instalar Complemento":

![plugin](https://user-images.githubusercontent.com/33760784/197593873-f3a3e1d4-269a-4c8d-98e8-c2efa12b2fe7.png)



