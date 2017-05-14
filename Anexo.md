* Curso de Cordova/PhoneGap

* Ao criar o web service o tipo de transação da unidade de persistência parou de funcionar e estava configurada para 'resource_local'. Existe uma limitação no tipo de transação da U.P. se for 'resource_local'.
A solução foi criar um Pool de conexão.
* Foi necessário atribuir uma senha para o usuário root no MySQL Server (./mysqladmin -p -u root password) '123', para funcionar o pool de conexão dentro do Glassfish 4.1.