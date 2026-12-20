ROTINA LOMBAR — projeto Android

O QUE ESTÁ INCLUÍDO
- Aplicação Android (Java + WebView) com o plano offline incorporado.
- Calendário, exercícios, hábitos, registo de suplementos e dor.
- Notificação diária aproximada às 20:00.
- Reagendamento do lembrete após reiniciar o telemóvel.
- Armazenamento local do WebView; não necessita de internet.

COMO GERAR A APK
1. Instala o Android Studio num computador.
2. Abre Android Studio > Open e seleciona esta pasta (RotinaLombarAndroid).
3. Aceita a sincronização Gradle e instala o Android SDK Platform 35, se solicitado.
4. Para gerar uma APK de teste: Build > Build Bundle(s) / APK(s) > Build APK(s).
5. A APK de debug ficará normalmente em app/build/outputs/apk/debug/app-debug.apk.
6. Transfere essa APK para o Android e permite a instalação a partir dessa origem, se o Android pedir.

NOTIFICAÇÕES
- O lembrete diário está configurado para as 20:00, com temporização aproximada pelo Android.
- Na primeira abertura, permite notificações.
- O Android pode atrasar notificações para poupar bateria.

LIMITAÇÕES / SEGURANÇA
- Este pacote é o projeto-fonte Android, não uma APK já compilada.
- Para publicar na Play Store ou distribuir uma versão final, deve ser criada uma APK/AAB assinada.
- Os registos são locais. Desinstalar a aplicação ou limpar os dados pode apagá-los.
- A aplicação não fornece aconselhamento médico nem recomenda suplementos/doses.
