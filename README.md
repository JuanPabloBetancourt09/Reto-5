# Reto- I I I
import java.util.Scanner;
import java.util.Random;

public class RetoCarisellazo {
    public static void main(String[] args) {
        Scanner lectura = new Scanner(System.in);
        Random aleatorio = new Random();

        int eleccionUsuario;
        int moneda; / 1 = Cara, 2 = Sello

        System.out.println("Elija una opcion:");
        System.out.println("1. Cara");
        System.out.println("2. Sello");
        eleccionUsuario = lectura.nextInt();

        /Genera un numero entre 1 y 2
        moneda = aleatorio.nextInt(2) + 1;

        if (moneda == 1) {
            System.out.println("La moneda cayo en: Cara");
        } else {
            System.out.println("La moneda cayo en: Sello");
        }

        if (eleccionUsuario == moneda) {
            System.out.println("¡Ganaste!");
        } else {
            System.out.println("Perdiste, sigue intentando.");
        }

        lectura.close();
    }
}
