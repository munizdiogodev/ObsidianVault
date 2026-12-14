Só deixando registrado caso queira conectar em um navegador e colocar dados de email e senha

```python

 with sync_playwright() as p:

        navegador = p.chromium.launch(channel="msedge", headless=False,args=["--start-maximized"], slow_mo=500)

        load_dotenv(Path(__file__).resolve().parent / ".env")

        email = os.getenv("TOPTHERM_EMAIL")

        senha = os.getenv("TOPTHERM_SENHA")

        try:

            context = navegador.new_context(no_viewport=True)

            pagina = context.new_page()

            pagina.goto(URL_LOGIN_SSO)

            pagina.locator('input[formcontrolname="username"]').fill(email)

            pagina.locator('input[formcontrolname="password"]').fill(senha)

            pagina.get_by_role("button",name="login").click()

            pagina.wait_for_url(

  

                "**/sso/carroussel*",

                timeout=30000

  

            )

  
  

            pagina.goto(URL_DASH_WPP)

  

            identificarNumeros(pagina)

```