# Comandos importantes

`sudo service couchdb status/stop/start`

`sudo systemctl status/stop/start docker`

Con el siguiente comando se puede subir un conjunto de datos a CouchDB: 
`curl -d @DATANAME.json -H "Content-type: application/json" -X POST http://127.0.0.1:5984/DBName/_bulk_docs`

Para ingresar a CouchDB desde el navegador: `http://127.0.0.1:5984/_utils`

# CouchDB
usuario: admin

contraseña: UTPLUTPL

# Docker
usuario: admin

contraseña: 1234

# Nota
No puede estar CouchDB y Docker iniciados a la vez ya que se inician en el mismo puerto, verificar si hay uno iniciado antes de iniciar el otro.