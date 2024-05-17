- Passo a passo
novo projeto -> maven project -> marcar "create a simple project"


add a dep abaixo no pom.xml logo acima da linha do </project>

<dependencies>
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.13.2</version>
		</dependency>
	</dependencies>

salvar o projeto para poder fazer o download
-----------------------------------------------------------------------------------------------------------------------------------------------------------
NO CARRO CRIAR MESMA CLASSE CARRO
AGORA CRIAR CARRO TEST
package carro_junit_turma_azul;
import static org.junit.Assert.assertArrayEquals;
import static org.junit.Assert.assertEquals;

import org.junit.Test;


public class CarroTest {
	
	//ligado
	@Test
	public void testeLigado() {
		Carro carro =  new Carro();
		/*cc1.modelo = "Altis premium ";
		cc1.marca = "Toyota";
		cc1.veloMax = 250;*/
		carro.ligar();
		assertArrayEquals(true, 0, carro);

	}
	
	//desligado
	@Test
	public void testeDesligado() {
		Carro carro =  new Carro();
		/*cc1.modelo = "Altis premium ";
		cc1.marca = "Toyota";
		cc1.veloMax = 250;*/
		carro.ligar();
		assertEquals(false, carro);

	}
	
	
	@Test
	//acelerar
	public void testeAcelerarNormal() {
		Carro carro =  new Carro();
		carro.veloMax = 250;
		carro.ligar();
		assertEquals(true, carro);
		carro.acelerar(100);
		assertEquals(100, carro);
	}
	
	//acelerar
		public void testeAcelerarUltrapassando() {
			Carro carro =  new Carro();
			carro.veloMax = 250;
			carro.ligar();
			assertEquals(true, carro);
			carro.acelerar(300);
			assertEquals(100, carro);
		}
	
}
------------------------------------------------------------------------------------------------------------------------------------------------------------
package carro_junit_turma_azul;
import static org.junit.Assert.assertArrayEquals;
import static org.junit.Assert.assertEquals;

import org.junit.Test;


public class CarroTest {
	
	//ligado
	@Test
	public void testeLigado() {
		Carro carro =  new Carro();
		/*cc1.modelo = "Altis premium ";
		cc1.marca = "Toyota";
		cc1.veloMax = 250;*/
		carro.ligar();
		assertArrayEquals(true, 0, carro);

	}
	
	//desligado
	@Test
	public void testeDesligado() {
		Carro carro =  new Carro();
		/*cc1.modelo = "Altis premium ";
		cc1.marca = "Toyota";
		cc1.veloMax = 250;*/
		carro.ligar();
		assertEquals(false, carro);

	}
	
	
	@Test
	//acelerar
	public void AcelerarSucessoTest() {
		// cenário
		Carro carro =  new Carro();
		carro.ligar();
		assertEquals(true, carro);
		// ação
		carro.acelerar(50);
		assertEquals(0, carro.veloAtual, 0.1);
	}
	
	//acelerar
		public void testeAcelerarUltrapassando() {
			Carro carro =  new Carro();
			carro.veloMax = 250;
			carro.ligar();
			assertEquals(true, carro);
			carro.acelerar(300);
			assertEquals(100, carro);
		}
	
}


