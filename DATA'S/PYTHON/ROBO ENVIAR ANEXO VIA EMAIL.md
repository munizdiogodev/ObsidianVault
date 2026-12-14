[Como Enviar Anexos por Email com Python | Asimov Academy](https://hub.asimov.academy/tutorial/como-enviar-anexos-por-email-com-python/)



```PYTHON
     host= 'smtp.toptherm.com.br'

     porta= 465

     #usando a biblioteca smpt para apenas enviar email

     with smtplib.SMTP_SSL(host=host,port=porta,timeout=30) as smtp:

          smtp.login(email,senha)

          print("Conexao estabelecida")
```
