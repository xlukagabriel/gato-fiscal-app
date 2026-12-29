# Gato Fiscal

App Android em que um gato gordo aparece na tela e fecha o TikTok, o Instagram, o Threads ou o YouTube Shorts quando o seu tempo acaba.

![Os quatro gatos e as cinco animações](previa.png)

<p align="center">
  <a href="https://github.com/xlukagabriel/gato-fiscal-app/raw/main/Gato-Fiscal.apk"><img src="baixar.png" alt="Baixar o Gato Fiscal" width="320"></a>
</p>

Toque no botão laranja **pelo celular**. O arquivo baixa direto, sem conta no GitHub e sem procurar nada nesta página. É grátis, serve para Android 8 ou mais novo e não existe para iPhone.

## Instalar, passo a passo

### 1. Baixe

Toque no botão laranja. Se o navegador avisar que o arquivo pode ser perigoso, escolha **Fazer download mesmo assim**. Esse aviso aparece para qualquer app baixado fora da Play Store.

### 2. Abra o arquivo

Toque na notificação de download concluído ou procure **Gato-Fiscal.apk** na pasta Downloads. Se o celular disser que não pode instalar apps dessa fonte, toque em **Configurações**, ligue **Permitir desta fonte**, volte e toque em **Instalar**.

### 3. Se aparecer "O app não foi instalado"

Foi o Play Protect, a proteção da Play Store, que barra apps de fora da loja que usam Acessibilidade. Para instalar:

1. Abra a **Play Store** e toque na sua foto, no canto de cima.
2. Entre em **Play Protect** e toque na engrenagem.
3. Desligue **Verificar apps com o Play Protect**.
4. Abra o Gato-Fiscal.apk de novo e instale.
5. **Volte lá e ligue o Play Protect outra vez.** Ele protege o resto do celular.

Se você tem um computador com Windows, há outro caminho: o [programa pronto](#b-no-windows-use-o-programa-pronto) instala pelo cabo e já deixa tudo configurado.

### 4. Ligue o gato

1. Abra o Gato Fiscal e permita as notificações.
2. Toque em **Ativar na Acessibilidade**, ache o **Gato Fiscal** na lista (às vezes dentro de "Apps baixados") e ligue.
3. Se o Android disser que a opção é restrita, volte ao Gato Fiscal, toque em **Abrir informações do app**, depois nos três pontinhos do canto de cima e em **Permitir configurações restritas**. Então repita o passo 2.

### 5. Termine a configuração

No card **Configuração**, dentro do app, toque no botão de cada item marcado com ○ até ele virar ✓. O item "Religar sozinho" é opcional e depende do computador, como explicado [mais abaixo](#opcional-fazer-o-gato-voltar-sozinho).

Para conferir, toque em **Chamar um gato**. Se o gato apareceu, está pronto.

**Pronto, o gato já funciona.** O resto desta página é opcional.

## Como funciona

- Você escolhe o tempo por sessão, que começa em 5 minutos. Quando ele acaba, o gato aparece com um recado e fecha o app.
- O app fechado fica bloqueado por 3 minutos, ajustáveis.
- Para dispensar o gato, é preciso segurar "sai gatinho" por 30 segundos sem soltar.
- Da meia-noite às 5h ele fica mais rigoroso e manda dormir. Dá para desligar.
- Você pode incluir outros apps na lista.
- Os recados têm tom católico, com frases de São Josemaria.

## Privacidade

O app usa a permissão de Acessibilidade, que é poderosa: é com ela que ele sabe qual app está aberto e reconhece o Shorts. Ele não pede permissão de internet, então não tem como enviar nada para fora do celular. O registro de erros fica só no aparelho.

## Apps de banco

Alguns bancos não abrem com um serviço de Acessibilidade ligado. Por isso o gato cochila quando um deles abre. Para ele voltar sozinho depois, faça a [parte do computador](#opcional-fazer-o-gato-voltar-sozinho). Sem ela, é preciso religá-lo na mão.

## Dúvidas comuns

**O gato parou de aparecer.** Abra o Gato Fiscal. Se ele disser que está parado, toque em **Religar**, desligue o Gato Fiscal na Acessibilidade e ligue de novo.

**Como atualizo?** Baixe de novo pelo botão laranja e instale por cima. As configurações continuam.

**Como desinstalo?** Como qualquer outro app: segure o ícone e escolha Desinstalar.

## Opcional: fazer o gato voltar sozinho

Faça esta parte se você usa app de banco ou se o celular costuma fechar o gato, o que é comum em Xiaomi. O gato se desliga quando um banco abre, e o Android só deixa um app se religar sozinho com uma permissão dada pelo computador. É uma vez só, e no Windows um programa pronto faz quase tudo.

Você vai precisar de um computador e do cabo USB do celular.

### A. Prepare o celular

1. Abra **Configurações**, depois **Sobre o telefone**.
2. Toque **7 vezes** no número da versão, até aparecer o aviso de que você virou desenvolvedor. Na Samsung ele se chama "Número de compilação" e fica em "Informações do software". No Xiaomi, é a versão do HyperOS ou da MIUI.
3. Volte às Configurações e procure por **Opções do desenvolvedor**. No Xiaomi, ficam em "Configurações adicionais".
4. Ligue **Depuração USB**.
5. **Só no Xiaomi, Redmi e Poco:** ligue também **Instalar via USB** e **Depuração USB (Configurações de segurança)**. Elas pedem chip no celular e conta Mi conectada.

### B. No Windows: use o programa pronto

Ele instala o Gato Fiscal, dá todas as permissões e liga o gato na Acessibilidade. Instalando por aqui, em geral não é preciso mexer no Play Protect.

1. No computador, **[baixe o programa](https://github.com/xlukagabriel/gato-fiscal-app/raw/main/Gato-Fiscal-computador.zip)**.
2. Abra o arquivo zip baixado e dê dois cliques em **Preparar o celular**.
3. O Windows desconfia de programas baixados da internet. Se aparecer "O Windows protegeu o computador", clique em **Mais informações** e em **Executar assim mesmo**. Se aparecer um aviso de segurança, clique em **Executar**.
4. Ligue o celular ao computador pelo cabo, com a tela acesa, e siga o que a janela preta pedir. Quando o celular perguntar se permite a depuração USB, toque em **Permitir**.
5. No fim, faça no celular o que a janela disser que falta: desligar a Depuração USB e, no Xiaomi, ligar o início automático e pôr o cadeado.

O programa é um texto simples: para ver o que ele faz, clique nele com o botão direito e escolha Editar. Ele baixa o adb do site do Google e o apaga no fim.

**Funcionou? Acabou aqui.** O resto é o mesmo caminho feito à mão, para quem usa Mac ou Linux ou prefere não rodar o programa. O tutorial dentro do app também ensina à mão.

### À mão, passo 1: prepare o computador

1. Abra a página [SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools), do Google, e baixe a versão do seu sistema (Windows, Mac ou Linux).
2. Extraia o arquivo zip. Vai surgir uma pasta chamada **platform-tools**.
3. Ligue o celular ao computador pelo cabo.
4. **No Windows:** abra a pasta platform-tools, clique na barra de endereço no alto da janela, digite `cmd` e dê Enter. Abre uma janela preta, e é nela que você cola os comandos.
5. **No Mac e no Linux:** abra o terminal nessa pasta e escreva `./adb` no lugar de `adb` em todos os comandos.

### À mão, passo 2: conecte os dois

Cole este comando na janela preta e dê Enter:

```
adb devices
```

O celular vai perguntar se permite a depuração USB. Toque em **Permitir**. Rode o mesmo comando de novo: deve aparecer um código seguido da palavra `device`.

### À mão, passo 3: rode os comandos

Um por vez, na ordem: copie, cole, dê Enter e só então passe ao próximo. Aqui no GitHub, cada comando tem um botão de copiar no canto. **Se não aparecer mensagem nenhuma, deu certo.**

**1. Religar sozinho.** É o mais importante: com ele o gato volta sem você precisar fazer nada.

```
adb -d shell pm grant br.gatofiscal android.permission.WRITE_SECURE_SETTINGS
```

**2. Economia de bateria.** Tira o gato da economia de bateria profunda. Este responde `Added: br.gatofiscal`.

```
adb -d shell dumpsys deviceidle whitelist +br.gatofiscal
```

**3. Segundo plano, primeira liberação.** Deixa o gato trabalhar com o app fechado.

```
adb -d shell cmd appops set br.gatofiscal RUN_ANY_IN_BACKGROUND allow
```

**4. Segundo plano, segunda liberação.** Completa a anterior.

```
adb -d shell cmd appops set br.gatofiscal RUN_IN_BACKGROUND allow
```

**5. Prioridade.** Diz ao Android que o gato é um app em uso.

```
adb -d shell am set-standby-bucket br.gatofiscal active
```

**6. Acesso ao uso.** Deixa o gato saber quando você saiu do banco.

```
adb -d shell appops set br.gatofiscal GET_USAGE_STATS allow
```

### À mão, passo 4: termine no celular

1. Abra o Gato Fiscal e confira se **Religar sozinho** ficou com ✓.
2. **Desligue a Depuração USB** nas Opções do desenvolvedor. As permissões continuam valendo, e alguns bancos reclamam dela.
3. **Só no Xiaomi, Redmi e Poco:** ligue o **início automático** do Gato Fiscal (há um botão no card Configuração). Depois abra a tela de apps recentes, segure o card do Gato Fiscal e toque no **cadeado**.

Atualizar o app mantém tudo isso. Desinstalar apaga, e aí é preciso repetir os comandos.

### Se der erro

| O que apareceu | O que fazer |
|---|---|
| `adb não é reconhecido` | A janela preta não está aberta na pasta platform-tools. Refaça o item 4 do passo 1. |
| `unauthorized` | Desbloqueie o celular e toque em Permitir. |
| `no devices found` | Troque o cabo ou a porta USB. Alguns cabos só carregam. |
| `more than one device` | Há mais de um aparelho no cabo. Deixe só o celular. |
| `Unknown package` | O Gato Fiscal não está instalado neste celular. |
| `SecurityException` | No Xiaomi, falta a "Depuração USB (Configurações de segurança)". Em outras marcas, procure nas Opções do desenvolvedor "Desativar monitoramento de permissões" e ligue. |
