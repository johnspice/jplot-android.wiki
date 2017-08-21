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


