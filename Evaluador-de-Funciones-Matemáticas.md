# Como usar en mi proyecto?
Esta clase aun Esta en desarrollo, no esta incluida en el Jplot

# Como se implementa.
### Evaluar expresión sin variables 
crea un objeto MatFuncion

        MatFuncion fx=new MatFuncion("2+34-cos(0)+sqr(4)");
        double res;
        if(fx.CheckSintaxis()){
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

* public  MatFuncion(String f) : es el constructor acepta una cadena String con la expresión matemática a evaluar 
* public boolean CheckSintaxis();evaluated la sintaxis de la función pasada en el constructor retorna un true si la sintaxis es correcta y un false si la sintaxis tiene algun error. 