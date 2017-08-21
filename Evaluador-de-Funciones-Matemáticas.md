# Como usar en mi proyecto?
Esta clase aun Esta en desarrollo, no esta incluida en el Jplot
baja el .aar y agrégalo a tu proyecto Android studio.

# Como se implementa.

 crea un objeto MatFuncion
        MatFuncion fx=new MatFuncion("2*x+1+c");
        if(fx.CheckSintaxis()){

            fx.EvaluaEn('x',4);
            fx.EvaluaEn('c',-2);
            Toast.makeText(this,"r="+fx.Resultado(),Toast.LENGTH_LONG).show();

        }

        else{
            Toast.makeText(this,"error en sintaxis",Toast.LENGTH_LONG).show();
        } 