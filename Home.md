`GET /autos/marcas/
	Response:
		codigoMarca
		descripcionMarca
		codigoMarcaAPESEG
		
GET /autos/marcas/23456/modelos/
	Response:
		codigoModelo
		descripcionModelo
		codigoModeloAPESEG
		tipoRiesgo
		claseVehiculo
		codigoClasificacion
		numeroPuertas
		
		
GET /APESEG/<codigoMarcaAPESEG>/<codigoModeloAPESEG>/2018
	Response:
		minimoValor
		maximoValor
		ratioValor

GET  /personas/clientes/12345678
	Response:
		tipoDocumento
		tipoPersona
		nombre
		apellidoPaterno
		apellidoMaterno
		direccion
		telefono
		nacionalidad
		
		
POST /personas/clientes/
	Request:		
		tipoDocumento
		numeroDocumento
		tipoPersona
		nombres
		apellidoPaterno
		apellidoMaterno
		direccion
		telefono
		nacionalidad
		






`