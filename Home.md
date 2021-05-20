1. Install the package from https://www.nuget.org/packages/AmagiTech.GoogleReCaptcha/

2. write google recaptcha secret and client keys to the appsettings.json file

`"GoogleReCaptchaSettings": {
    "SecretKey": "",
    "ClientKey": "",
    "UseCaptcha": true
  },`


3. Add the following lines to the ConfigureServices method in the startup.cs file 
 
` services.AddSingleton(Configuration.GetSection("GoogleReCaptchaSettings")
    .Get<GoogleReCaptchaSettings>(q => q.BindNonPublicProperties = true));
 services.AddScoped<IGoogleReCaptchaGateway, GoogleReCaptchaGateway>();
 services.AddScoped<ReCaptchaAttribute, ReCaptchaAttribute>();`

4. Add the following lines to the Views/_ViewImports.cshtml file


`@using AmagiTech.GoogleReCaptcha
@addTagHelper "*, AmagiTech.GoogleReCaptcha"`

5. Add Google Recaptcha js file for using it

` <script src="https://www.google.com/recaptcha/api.js" async defer></script>`

6. if you will use v2 use just like below
`<recaptchaV2></recaptchaV2>`

or
`<recaptchaV2 is-form="true"></recaptchaV2>`

for v3
`<recaptchaV3Button 
data-callback="onSubmit" 
data-action="submit">Gönder</recaptchaV3Button>`

`<script>
        function onSubmit(token) {
            var formV3 = document.getElementById("formName");
            formV3.submit();
        }
</script>`

7. Use `[ServiceFilter(typeof(ReCaptchaAttribute))]` attributes on post actions to check is valid recaptcha. If there is error it gives ModelState.Error for it
For now I wrote them in Turkish language you can modify it for yourself. 

`[HttpPost]
[ServiceFilter(typeof(ReCaptchaAttribute))]
public IActionResult Index(SampleModel model)
        {
            if (ModelState.IsValid)
            {
                // Successfully passed Recaptcha Validation
                return RedirectToAction("Success");
            }    
            return View(model);
        }`

