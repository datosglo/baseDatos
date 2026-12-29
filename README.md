# baseDatos
# Power Automate - desencadenadores
!--Siempre es el nombre Logico

 filtros de true - false

https://powerusers.microsoft.com/t5/Building-Flows/oData-filter-issue-with-a-boolean-field/td-p/553350

 Control de simultaneidad condicion de desencadenador

@or(equals(triggerBody(?['leadsourcecode'],206430004), equals(triggerBody()?['leadsourcecode'],206430005))

@equals(triggerBody()?['statecode'],1) de cuando tomamos un campo de la oportunidad

@or(equals(triggerOutputs()?['body/mt_motivonocontacto_contacto'],'En Proceso de transferencia de contrato'), equals(triggerOutputs()?['body/mt_motivonocontacto_contacto'],'En Proceso de documentación por

titular fallecido'))

@equals(triggerBody()?['leadsourcecode'],206430014)

y en la parte de seleccionar columna se debe poner el nombre del campo logico.

 

Para hacer en no es igual

@not(equals(triggerBody()?['_modifiedby_value'],'8cc2233b-1a9a-ea11-a812-000d3ac17799'))

cuando es true un campo:

@equals(triggerOutputs()?['body/mt_verificaadmdoc_oportunidad'],true)

@equals(triggerOutputs()?['body/mt_iniciarcj_oportunidad'],true)

 

cuando es igual a tipo tarea - "Reunion presencial"

@equals(triggerBody()?['mt_tipotarea_tarea'],206430000)

 

 

Condiciones de if de cuenta y contacto

if(equals(triggerBody()?['mt_tipo_cliente'], 'PJ'), concat('/accounts/', triggerBody()?['mt_idn_d365']), )|

if(equals(triggerBody()?['mt_tipo_cliente'], 'PF'), concat('/contacts/', triggerBody()?['mt_idn_d365']), '')

 

 

@equals(triggerBody()?['mt_original_contacto'],206430000)

