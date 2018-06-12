package xg;

import java.io.File;
import java.io.FileNotFoundException;
import java.io.IOException;

public class Xg {

	static String _path = System.getProperty("user.dir");
	static String _sepa = File.separator;
	
	
	public static void main(String[] args) throws FileNotFoundException, IOException {
		
		String _p = "dcm-guias";
		String _nf = _path + _sepa + _p + ".cfg";
		System.out.println("_nf:" + _nf);
		
		WapaFileCfg wp = new WapaFileCfg(_nf);
		//wp.tree();
		wp.generate();
		
	}

}
