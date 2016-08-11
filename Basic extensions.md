For running the hybris suite following basic extensions have to be available:
- advancedsavedquery (bin/platform/ext/advancedsavedquery)  
    needs:  
    > impex  
    > processing  
    > catalog  
- catalog (bin/platform/ext/catalog)  
    needs:  
    > validation  
    > commons  
- comments (bin/platform/ext/comments)  
    needs:  
    > impex  
    > processing  
    > catalog  
    > workflow  
- commons (bin/platform/ext/commons)  
- config (config)  
- core (bin/platform/ext/core)  
- deliveryzone (bin/platform/ext/deliveryzone)  
- europe1 (bin/platform/ext/europe1)  
    needs:  
    > impex  
    > catalog  
- hac (bin/platform/ext/hac)  
    needs:  
    > impex  
    > catalog  
    > processing  
    > platformservices  
- impex (bin/platform/ext/impex)  
    needs:  
    > processing  
- maintenanceweb (bin/platform/ext/maintenanceweb)  
    needs:  
    > core  
- mediaweb (bin/platform/ext/mediaweb)  
    needs:  
    > core  
- paymentstandard (bin/platform/ext/paymentstandard)  
- platform (bin/platform)  
- platformservices (bin/platform/ext/platformservices)  
    needs:  
    >europe1  
    > impex  
    > processing  
    > deliveryzone  
    > paymentstandard  
- processing (bin/platform/ext/processing)  
    needs:  
    > commons  
    > scripting  
- scripting (bin/platform/ext/scripting)  
- testweb (bin/platform/ext/testweb)  
    needs:  
    > core  
- validation (bin/platform/ext/validation)  
    needs:  
    > impex  
- workflow (bin/platform/ext/workflow)  
    needs:  
    > catalog  
    > commons  
    > platformservices  
    > processing