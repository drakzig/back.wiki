package xg;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileWriter;
import java.io.IOException;
import java.io.InputStreamReader;
import java.text.Normalizer;
import java.util.HashMap;
import java.util.Map;
import java.util.regex.Pattern;

public class WapaFileCfg {

	private CfgFull _cfgFull = new CfgFull();

	public WapaFileCfg(String _nf) throws FileNotFoundException, IOException {
		String line;
		BufferedReader in = new BufferedReader(new InputStreamReader(new FileInputStream(_nf), "utf-8"));
		while ((line = in.readLine()) != null) {
			_cfgFull.setLine(line);
		}
	}

	public void tree() {
		_cfgFull.tree();
	}

	public void generate() throws IOException {
		_cfgFull.generate();
	}

}

class CfgFull {
	private Env _env = null;
	private Map<String, UiGeneric> _uis = new HashMap<String, UiGeneric>();
	private UiGeneric _ui;
	private int _nTit = 0;
	private int _nStit = 0;
	private int _nTxt = 0;

	Traductor _tr;

	public void setLine(String line) {
		if (!line.trim().equals("") && !line.trim().startsWith("#")) {
			_tr = new Traductor(line);
			_tr.procesa();

			System.out.println("----------------------------------------------------------");
			for (Map.Entry<String, String> entry : _tr._dats.entrySet()) {
				String key = entry.getKey();
				String val = entry.getValue();
				System.out.println("[" + key + "]=[" + val + "]");
			}

			String o = _tr._dats.get("object");
			if (o.equals("env")) {
				_env = new Env();
			}
			if (o.equals("web-model")) {
				_env._wmod.set_filePath(_tr._dats.get("path"));
			}
			if (o.equals("web-view")) {
				_env._wvie.set_filePath(_tr._dats.get("path"));
			}
			if (o.equals("web-controller")) {
				_env._wcon.set_filePath(_tr._dats.get("path"));
			}
			if (o.equals("web-messages")) {
				_env._wmes.set_filePath(_tr._dats.get("path"));
			}

			if (o.equals("ui-form")) {
				_ui = new UiForm(_tr._dats.get("label"));
				this._uis.put(_ui._att, _ui);
				this._nTit = 1;
				this._nStit = 1;
				this._nTxt = 1;
			}

			if (o.equals("title")) {
				Tit t = new Tit(_tr._dats.get("label"));
				_ui._flds.put("tit." + Utils.zeroIz(this._nTit++, 2), t);
			}
			if (o.equals("subtitle")) {
				SubTit st = new SubTit(_tr._dats.get("label"));
				_ui._flds.put("subtit." + Utils.zeroIz(this._nStit++, 2), st);
			}
			if (o.equals("label")) {
				Lbl lb = new Lbl(_tr._dats.get("label"));
				_ui._flds.put("txt." + Utils.zeroIz(this._nTxt++, 3), lb);
			}
			if (o.equals("get")) {
				FldTxt tx = new FldTxt(	_tr._dats.get("label"), 
										_tr._dats.get("att"),
										_tr._dats.get("type"),
										_tr._dats.get("valid")
										);
				_ui._flds.put("txt." + Utils.zeroIz(this._nTxt++, 3), tx);
			}
			if (o.equals("radio")) {
				FldRadio ra = new FldRadio(_tr._dats.get("att"));
				_ui._flds.put("txt." + Utils.zeroIz(this._nTxt++, 3), ra);
			}
			if (o.equals("list")) {
				FldList li = new FldList(_tr._dats.get("att"));
				_ui._flds.put("txt." + Utils.zeroIz(this._nTxt++, 3), li);
			}
			if (o.equals("click")) {
				Btn bt = new Btn(_tr._dats.get("label"));
				_ui._flds.put("txt." + Utils.zeroIz(this._nTxt++, 3), bt);
			}

		}
	}

	/*
	 * Recorre el arbol de definiciones desde las UI.
	 */
	public void tree() {
		for (Map.Entry<String, UiGeneric> entry : _uis.entrySet()) {
			String key = entry.getKey();
			UiGeneric _i = entry.getValue();
			System.out.println("------------------------------------------------------------------");
			_i.tree();
		}
	}

	/*
	 * Recorre el arbol de objetos, igual que <tree> para iniciar la generacion de
	 * elementos segun su tipo o clase.
	 */
	public void generate() throws IOException {
		for (Map.Entry<String, UiGeneric> entry : _uis.entrySet()) {
			String key = entry.getKey();
			UiGeneric _i = entry.getValue();
			System.out.println("------------------------------------------------------------------");

			/* Se genera los Msg de cada From (en un solo archivo de Msg) */
			_i.generateMessage(_env._wmes);

			/* Se genera los View (HTML) en sus correspondientes HTML */
			_i.generateFormUI(_env._wvie);

			/* Se genera los Controller */
			_i.generateControllers(_env._wcon);

			/* Se genera los Model */
			_i.generateModel(_env._wmod);

		}
	}

}

class Env {
	public WebModel _wmod = null;
	public WebView _wvie = null;
	public WebController _wcon = null;
	public WebMessage _wmes = null;

	public Env() {
		_wmod = new WebModel();
		_wvie = new WebView();
		_wcon = new WebController();
		_wmes = new WebMessage();
	}

}

/* ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++ */
class FileObjectGeneric {
	protected String _filePath;

	public String get_filePath() {
		return _filePath;
	}

	public void set_filePath(String _filePath) {
		this._filePath = _filePath.trim();
	}

}

class WebModel extends FileObjectGeneric {

}

class WebView extends FileObjectGeneric {

}

class WebController extends FileObjectGeneric {

}

class WebMessage extends FileObjectGeneric {

}

/*
 * -----------------------------------------------------------------------------
 */
class UiGeneric {
	protected Map<String, FldGeneric> _flds = new HashMap<String, FldGeneric>();
	protected String _titulo;
	protected String _att;
	protected String _externalName;

	public void tree() {
		System.out.println("Ahora comenzamos con ((UiGeneric)) para " + this._att);

		/*
		 * Recorre la definicion de FLD para generar los campos.
		 */
		for (Map.Entry<String, FldGeneric> entry : this._flds.entrySet()) {
			String key = entry.getKey();
			FldGeneric _i = entry.getValue();
			_i.tree();
		}

	}

	public void generateMessage(WebMessage _wmes) throws IOException {
		String _nf = _wmes._filePath + "\\messages_es.gen.properties";

		if (new File(_nf).exists()) {
			System.out.println("*** No Genera Message (" + _nf + ") Ya existe");
		} else {
			System.out.println("Generando Message..." + _nf);
			BufferedWriter writer = new BufferedWriter(new FileWriter(_nf, true));

			writer.write("\n");
			writer.write(this._att + "." + this.getClass().getSimpleName().toLowerCase() + " = " + this._titulo
					+ "\n");
			for (Map.Entry<String, FldGeneric> entry : this._flds.entrySet()) {
				String key = entry.getKey();
				FldGeneric _i = entry.getValue();

				writer.write(this._att + "." + key + " = " + _i._texto + "\n");
			}
			writer.close();
		}
	}

	public void generateFormUI(WebView _wvie) throws IOException {
		String _nf = _wvie._filePath + "\\" + this._att + ".HTML";
		if (new File(_nf).exists()) {
			System.out.println("*** No Genera FormHTML (" + _nf + ") Ya existe");
		} else {
			System.out.println("Generando FormHTML..." + _nf);
			BufferedWriter writer = new BufferedWriter(new FileWriter(_nf));

			writer.write("<!DOCTYPE html>\n");
			writer.write("<html lang=\"en\" xmlns=\"http://www.w3.org/1999/xhtml\" xmlns:th=\"http://www.thymeleaf.org\">\n");
			writer.write("   <head>\n");
			writer.write("      <meta charset=\"ISO-8859-1\"/>\n");
			writer.write("   </head>\n");
			writer.write("   <body>\n");
			
			writer.write("   <div class=\"wrap\">\n");
			writer.write("      <form method=\"POST\" th:action=\"@{/" + this._att + "}\" th:object=\"${"
					+ this._att + "}\" onsubmit=\"return validate(this);\">\n");

			writer.write("         <table>\n");

			for (Map.Entry<String, FldGeneric> entry : this._flds.entrySet()) {
				String key = entry.getKey();
				FldGeneric _i = entry.getValue();

				if (_i.getClass().getSimpleName().equals("FldTxt") || 
					_i.getClass().getSimpleName().equals("FldRadio") ||
					_i.getClass().getSimpleName().equals("FldList")
					) {

					writer.write("            <tr>\n");

					writer.write("                <!-- " + _i.getClass().getSimpleName() + " -->\n");
					writer.write("                <td th:utext=\"#{" + this._att + "." + key + "}\"></td>\n");

					writer.write(
							"                <td><input type=\"text\" th:field=\"*{" + _i._att + "}\"/></td>\n");
					
					if (_i._valid != null && !_i._valid.equals("")) {
						writer.write(
								"                <td th:if=\"${#fields.hasErrors('" + _i._att + "')}\" th:errors=\"*{" + _i._att + "}\">Name error</td>\n");
					}

					writer.write("            </tr>\n");
				}
				
				if (_i.getClass().getSimpleName().equals("Btn")
					) {

						writer.write("            <tr>\n");

						writer.write("                <!-- " + _i.getClass().getSimpleName() + " -->\n");

						writer.write(
								"                <td><input type=\"submit\" th:attr=\"value=#{"+_i._att+"}\" /></td>\n");

						writer.write("            </tr>\n");
					}

			}

			writer.write("         </table>\n");

			writer.write("      </form>\n");
			writer.write("   </div>\n");

			writer.write("   </body>\n");
			writer.write("</html>\n");
			
			writer.close();
		}
	}

	public void generateControllers(WebController _wcon) throws IOException {
		String _nf = _wcon._filePath + "\\" + this._externalName + "Controller.java";
		if (new File(_nf).exists()) {
			System.out.println("*** No Genera Controller (" + _nf + ") Ya existe");
		} else {
			System.out.println("Generando Controller..." + _nf);
			BufferedWriter writer = new BufferedWriter(new FileWriter(_nf));

			writer.write("@Controller\n");
			writer.write("public class " + this._externalName + "Controller {\n");

			writer.write("\n");

			writer.write("   @GetMapping(value=\"/"+this._att+"\")\n");
			writer.write("   public String " + this._externalName + "(Model model) {\n");
			writer.write("\n");
			writer.write("      model.addAttribute(\"" + this._att + "\", new " + this._externalName
					+ "Request());\n");
			writer.write("\n");
			writer.write("      return \"" + this._att + "\";\n");
			writer.write("   }\n");

			
			
			
			for (Map.Entry<String, FldGeneric> entry : this._flds.entrySet()) {
				String key = entry.getKey();
				FldGeneric _i = entry.getValue();

				if (_i.getClass().getSimpleName().equals("Btn")
					) {

					writer.write("\n");

					writer.write("   @PostMapping(value=\"/"+this._att+"\")\n");
					writer.write("   public String " + 
					                _i._att + 
					                "(Model model, \r\n" + 
							"			@Valid @ModelAttribute(value=\""+this._att+"\") " + 
					                this._externalName + "Request "+this._att+", BindingResult bindingResult)  {\n");
					writer.write("\n");
					writer.write("      if (bindingResult.hasErrors()) {\n");
					writer.write("         return \"" + this._att + "\";\n");
					writer.write("      }\n");
					writer.write("\n");
					writer.write("      return \"" + _i._att + "\";\n");
					writer.write("   }\n");
					writer.write("}\n");

				}

			}

			
			
			
			
			

			writer.close();
		}
	}

	public void generateModel(WebModel _wmod) throws IOException {

		if (FieldInputs() > 0) {

			generateModelRequest(_wmod); 
			

		}
	}

	
	
	
	
	private void generateModelRequest(WebModel _wm) throws IOException {

		String _nf = _wm._filePath + "\\" + this._att + "\\" + this._externalName + "Request.java";

		File files = new File(_wm._filePath + "\\" + this._att);
		if (!files.exists()) {
			if (files.mkdirs()) {
				System.out.println("Multiple directories are created!");
			} else {
				System.out.println("Failed to create multiple directories!");
			}
		}

		if (new File(_nf).exists()) {
			System.out.println("*** No Genera Model (" + _nf + ") Ya existe");
		} else {

			System.out.println("Generando Model..." + _nf);
			BufferedWriter writer = new BufferedWriter(new FileWriter(_nf));

			writer.write("\n");
			writer.write("public class " + this._externalName + "Request {\n");

			writer.write("\n");

			for (Map.Entry<String, FldGeneric> entry : this._flds.entrySet()) {
				String key = entry.getKey();
				FldGeneric _i = entry.getValue();

				if (_i.getClass().getSimpleName().equals("FldTxt")
						|| _i.getClass().getSimpleName().equals("FldRadio")
						|| _i.getClass().getSimpleName().equals("FldList")) {

					writer.write("\n");

					if (_i._valid != null && !_i._valid.equals("")) {
						writer.write(
								 "   @NotEmpty\n");
					}
					writer.write("   private String " + _i._att + ";\n");

					writer.write("\n");
				}
			}

			writer.write("}\n");

			writer.close();
		}
	}

	
	
	
	private int FieldInputs() {
		int cnt = 0;
		for (Map.Entry<String, FldGeneric> entry : this._flds.entrySet()) {
			String key = entry.getKey();
			FldGeneric _i = entry.getValue();

			if (_i.getClass().getSimpleName().equals("FldTxt") || _i.getClass().getSimpleName().equals("FldRadio")
					|| _i.getClass().getSimpleName().equals("FldList")) {
				cnt += 1;
			}
		}
		return cnt;
	}

}

class UiForm extends UiGeneric {
	public void tree() {
		System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
				+ this._att);
		super.tree();
	}

	public UiForm(String tit) {
		this._titulo = tit;
		this._att = Utils.canonical(tit);
		this._externalName = this._att.substring(0, 1).toUpperCase() + this._att.substring(1);
	}
}

/*
 * -----------------------------------------------------------------------------
 */
class FldGeneric {

	protected String _texto;
//	protected String _att;
	protected String _att;
	protected String _typ;
	protected String _valid;

	public void tree() {
		System.out.println("Ahora comenzamos con ((FldGeneric)) para " + this._att); //internalName);

	}

}

class Tit extends FldGeneric {
	public Tit(String st1) {
		this._texto = st1;
		this._att = Utils.canonical(st1);    //_att
	}

	public void tree() {
		System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
				+ this._att); //_att);
		super.tree();
	}
}

class SubTit extends FldGeneric {
	public SubTit(String st1) {
		this._texto = st1;
//		this._att = Utils.canonical(st1);
		this._att = Utils.canonical(st1);
	}

	public void tree() {
		System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
				+ this._att);
		super.tree();
	}
}

class Lbl extends FldGeneric {
	public Lbl(String st1) {
		this._texto = st1;
		this._att = Utils.canonical(st1);
	}

	public void tree() {
		System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
				+ this._att);
		super.tree();
	}
}

class FldTxt extends FldGeneric {

	public FldTxt(String st1, String t, String typ, String v) {
		this._texto = st1;
		this._att = t;
		this._att = t;
		this._typ = typ;
		this._valid = v;
	}

	public void tree() {
		System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
				+ this._att);
		super.tree();
	}
}

class FldRadio extends FldGeneric {

	public FldRadio(String st1) {
		this._att = st1;
	}

	public void tree() {
		System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
				+ this._att);
		super.tree();
	}
}

class FldList extends FldGeneric {

	public FldList(String st1) {
		this._att = Utils.canonical(st1);
	}

	public void tree() {
		System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
				+ this._att);
		super.tree();
	}
}

class Btn extends FldGeneric {

	public Btn(String st1) {
		this._texto = st1;
		this._att = Utils.canonical(st1);
	}

	public void tree() {
		System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ")."
				+ this._att);
		super.tree();
	}
}

/**************************************************************************************************************/
class Utils {

	static final Pattern DIACRITICS_AND_FRIENDS = Pattern
			.compile("[\\p{InCombiningDiacriticalMarks}\\p{IsLm}\\p{IsSk}]+");

	public static String canonical(String s) {
		String st = "";
		if (s.trim().length() > 0) {
			st = s.trim().replaceAll("/", " ").replaceAll("_", " ").replaceAll("-", " ").replaceAll("  ", " ");

			st = Normalizer.normalize(st, Normalizer.Form.NFD);
			st = DIACRITICS_AND_FRIENDS.matcher(st).replaceAll("");

			/*
			 * TODO: Ponemos mayuscula en la 1ra. letra despues de un <sp>
			 */
			boolean sw = false;
			boolean swFirst = true;
			String stx = "";
			for (int i = 0; i < st.length(); i++) {
				if (sw) {
					stx += st.substring(i, i + 1).toUpperCase();
					sw = false;
				} else {
					if (swFirst) {
						stx += st.substring(i, i + 1).toLowerCase();
						swFirst = false;
					} else {
						stx += st.substring(i, i + 1); // .toLowerCase();
					}
				}
				if (st.substring(i, i + 1).equals(" ")) {
					sw = true;
				} else {
					sw = false;
				}
			}
			st = stx;

			/*
			 * TODO: Revisamos si se juntan 2 o mas mayusculas seguidas, cambiamos por
			 * minusculas hasta el siguiente <sp>
			 */

			st = st.trim().replaceAll(" ", "");
		}
		return st;
	}

	public static String zeroIz(int n, int l) {
		String ret = "0000000000000000000000000000000";
		ret += String.valueOf(n);
		ret = ret.substring(ret.length() - l);
		return ret;
	}

}