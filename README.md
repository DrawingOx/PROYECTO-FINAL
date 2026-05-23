# PROYECTO-FINAL
PROYECTO FINA PD BRIGADA 9
#include <stdio.h>
#define sens 3
/*Estructura que contiene a las varaibles que usaremos durante todo el codigo
las cuales son variables de tipo arreglo*/
int i=0;
typedef struct
{
	float Temp[sens];
	float Hum[sens];
	float Oxg[sens];
	float CO2[sens];
	float Humo[sens];
	float agua;
}Cultivo;
//Porcedimientos
//Declaracion de los procedimientos de los que haremos uso en el void principal
void Datos(Cultivo Cult);
void Sistem(Cultivo *Cult);
void CambioAmbient(Cultivo *Cult);
void Agua(Cultivo *Cult);
void archivo(Cultivo Cult);
void Hisorial();
//Funiones utilizadas
float CalculoHR(float vP, float maxCap);

int main(void)
{
	Cultivo Lab;
	int opcion=0;
	int ciclos=0;
	
	 printf("\n====================================\n");
    printf(" CONFIGURACION INICIAL DEL CULTIVO\n");
    printf("====================================\n");
for (i=0;i<sens;i++)
	{
	printf("\n  sensor %d    \n", i+1);
    printf("Ingrese temperatura: ");
    scanf("%f",&Lab.Temp[i]);

    printf("Ingrese humedad: ");
    scanf("%f",&Lab.Hum[i]);

    printf("Ingrese nivel de oxigeno: ");
   scanf("%f",&Lab.Oxg[i]);

    printf("Ingrese el nivel de CO2: ");
    scanf("%f",&Lab.CO2[i]);
    
    printf("Ingrese el nivel de humo: ");
   scanf("%f",&Lab.Humo[i]);
   }
    printf("\nIngrese la cantidad de agua: ");
    scanf("%f",&Lab.agua);
/*Durante este for y hasta el momento de pedir los datos de agua se simulan al menos 
3 sensores de cada dato dsitintos, por lo que optamos por el uso de una estructura 
con arreglos de unidimensionales para llevar a cabo la pedida de datos*/
	do
	{
        printf("\n====================================\n");
        printf(" SISTEMA BASICO DE CULTIVO EN MARTE\n");
        printf("====================================\n");
        printf("1. Ver estado del cultivo\n");
        printf("2. Simular cambios ambientales\n");
        printf("3. Ver historial guardado\n");
        printf("4. Salir\n");
        printf("Seleccione una opcion: ");
        scanf("%d",&opcion);
        switch(opcion)
		{
    	}
    }while(opcion != 4);

	return 0;
}

void Datos(Cultivo Cult)
{

	printf("\n   Datos   \n");
	for (i=0;i<sens; i++)
	{
		printf("\n SENSOR %d", i+1);
		printf("TEMPERATURA: %.2f C", Cult.Temp[i]);
		printf("HUMEDAD: %.2f %", Cult.Hum[i]);
		printf("OXIGENO: %.2f %", Cult.Oxg[i]);
		printf("PPM DE CO2: %.2f ", Cult.CO2[i]);
		printf("HUMO: %.2f ", Cult.Humo[i]);
	}
	printf("\n Agua Disponible: %.2f litros\n",Cult.agua);
	
}
void Sistem(Cultivo *Cult)
{
	printf ("\n   REVISION DEL SISTEMA   \n");
	for (i=0; i<sens;i++)
	{
		// CONTROL DE TEMPERATURA 
        if((*cultivo).temperatura[i] < 19)
		{
            printf("\nALERTA SENSOR %d\n", i + 1);
            printf("Temperatura demasiado baja\n");
            printf("Activando calefaccion\n");
            (*Cult).Temp[i] =(*Cult).Temp[i] + 3;
        }

          if((*cultivo).temperatura[i] < 27.3)
			{
            printf("\nALERTA SENSOR %d\n", i + 1);
            printf("Temperatura alta\n");
            printf("Encendiendo ventiladores\n");

            (*Cult).Temp[i] =(*Cult).Temp[i] - 3;
        }

        /* CONTROL DE HUMEDAD */
        if((*cult).humedad[indice] < 54.4){

            printf("\nALERTA SENSOR %d\n",
            indice + 1);

            printf("Humedad demasiado baja\n");
            printf("Activando humidificadores\n");

            (*cultivo).humedad[indice] =
            (*cultivo).humedad[indice] + 10;
        }

        if((*cultivo).humedad[indice] > 72.7){

            printf("\nALERTA SENSOR %d\n",
            indice + 1);

            printf("Humedad demasiado alta\n");
            printf("Activando deshumidificadores\n");

            (*cultivo).humedad[indice] =
            (*cultivo).humedad[indice] - 10;
        }

        /* CONTROL DE OXIGENO */
        if((*cultivo).oxigeno[indice] < 19){

            printf("\nOxigeno bajo en sensor %d\n",
            indice + 1);

            printf("Liberando oxigeno\n");

            (*cultivo).oxigeno[indice] =
            (*cultivo).oxigeno[indice] + 3;
        }

        if((*cultivo).oxigeno[indice] > 23){

            printf("\nOxigeno alto en sensor %d\n",
            indice + 1);

            printf("Reduciendo oxigeno\n");

            (*cultivo).oxigeno[indice] =
            (*cultivo).oxigeno[indice] - 3;
        }

        /* CONTROL DE CO2 */
        if((*cultivo).co2[indice] < 1000){

            printf("\nCO2 bajo en sensor %d\n",
            indice + 1);

            printf("Liberando CO2\n");

            (*cultivo).co2[indice] =
            (*cultivo).co2[indice] + 200;
        }

        if((*cultivo).co2[indice] > 1500){

            printf("\nCO2 elevado en sensor %d\n",
            indice + 1);

            printf("Activando filtros\n");

            (*cultivo).co2[indice] =
            (*cultivo).co2[indice] - 200;
        }
	
	}
}
void CambioAmbient(Cultivo *Cult)
void Agua(Cultivo *Cult)
void archivo(Cultivo Cult)
void Hisorial()
//Funiones utilizadas
float CalculoHR(float vP, float maxCap);
