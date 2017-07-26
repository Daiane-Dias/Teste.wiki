Código Javascript usado num input exibe tecla digitada  pelo usuário.

 
 $(document).on("input keyup", "#texto",function Exibe() {
  
    var caracteresDigitados = $(this).val().length;
    

if(caracteresDigitados >=1){

    var x = document.getElementById("texto").value;
    document.getElementById("tecla").innerHTML = "Voce digitou: " + x;
    alert( "Voce digitou: " + x);
    cont++
}
});
