# Como usar en mi proyecto?
Esta clase aun Esta en desarrollo, no esta incluida en el Jplot

# Como se implementa.
### Evaluar expresión sin variables 
crea un objeto MatFuncion

        MatFuncion fx=new MatFuncion("2+34-cos(0)+sqr(4)");
        double res;
        if(fx.CheckSintaxis()){
        // este if es necesario ya que si la expresión esta mal podría provocar un bloqueo ANR.
            res=fx.Resultado();
            Toast.makeText(this,"resultado = "+res,Toast.LENGTH_LONG).show();
        }
        else{
            Toast.makeText(this,"error en sintaxis",Toast.LENGTH_LONG).show();
        }

### Evaluar expresión con 1 variable
        
         MatFuncion fx=new MatFuncion("x*[2+x+sqr(x)]");
         double res;
        if(fx.CheckSintaxis()){
            fx.EvaluaEn('x',4);
            res=fx.Resultado();
            Toast.makeText(this,"resultado = "+res,Toast.LENGTH_LONG).show();

        }

        else{
            Toast.makeText(this,"error en sintaxis",Toast.LENGTH_LONG).show();
        }
### Evalúa expresión multivariables

        MatFuncion fx=new MatFuncion("x*[2+x+sqr(x)]+c+y^2");
        double res;
        if(fx.CheckSintaxis()){

            fx.EvaluaEn('x',4);
            fx.EvaluaEn('c',-2);
            fx.EvaluaEn('y',3);
            res=fx.Resultado();
            Toast.makeText(this,"resultado = "+res,Toast.LENGTH_LONG).show();

        }

        else{
            Toast.makeText(this,"error en sintaxis",Toast.LENGTH_LONG).show();
        }

### Metodos Públicos de la clase MatFuncion

* public  MatFuncion(String f): es el constructor acepta una cadena String con la expresión matemática a evaluar 
* public boolean CheckSintaxis(): evalúa la sintaxis de la función pasada en el constructor retorna un true si la sintaxis es correcta y un false si la sintaxis tiene algun error. 
* public void EvaluaEn(char var,double value): se llama a este método si hay variables en la expresión se pasa un Char(la variable) un double(el valor de la variable). puede llamarse a este método tantas veces como variables se tengan.  
* public double Resultado(): devuelve(un double) el resultado de evaluar la expresión ya sustituidos los valores de la variable o de las variables. 