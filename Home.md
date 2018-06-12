only back-code...


package xg;

import java.io.BufferedReader;
import java.io.BufferedWriter;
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
            //System.out.println(line);
            _tr = new Traductor(line);
            _tr.procesa();
            
            System.out.println("----------------------------------------------------------");
            for (Map.Entry<String, String> entry : _tr._dats.entrySet()) {
                String key = entry.getKey();
                String val = entry.getValue();
                System.out.println("[" + key + "]=[" + val + "]");
            }//            Map<String,String> _dats = Traductor.procesaLinea(line);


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
                this._uis.put(_ui._internalName, _ui);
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
                FldTxt tx = new FldTxt(_tr._dats.get("label"), _tr._dats.get("att"));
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
        // System.out.println("_filePath:" + _filePath);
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
 * --------
 */
class UiGeneric {
    protected Map<String, FldGeneric> _flds = new HashMap<String, FldGeneric>();
    protected String _titulo;
    protected String _internalName;

    public void tree() {
        System.out.println("Ahora comenzamos con ((UiGeneric)) para " + this._internalName);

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
        System.out.println("Generando archivo..." + _nf);
        BufferedWriter writer = new BufferedWriter(new FileWriter(_nf, true));

        writer.write("\n");
        writer.write(
                this._internalName + "." + this.getClass().getSimpleName().toLowerCase() + " = " + this._titulo + "\n");
        for (Map.Entry<String, FldGeneric> entry : this._flds.entrySet()) {
            String key = entry.getKey();
            FldGeneric _i = entry.getValue();

            System.out.println("_i.getClass().getSimpleName()=" + _i.getClass().getSimpleName());
//            if (_i.getClass().getSimpleName().equals("Lbl") || 
//                    _i.getClass().getSimpleName().equals("Tit") || 
//                    _i.getClass().getSimpleName().equals("SubTit")
//                    ) {
                writer.write(this._internalName + "." + key + " = " + _i._texto + "\n");
//            }
        }
        writer.close();
    }

    public void generateFormUI(WebView _wvie) throws IOException {
        String _nf = _wvie._filePath + "\\" + this._internalName + ".HTML";
        System.out.println("Generando archivo..." + _nf);
        BufferedWriter writer = new BufferedWriter(new FileWriter(_nf));
        
        writer.write("<div class=\"wrap\">\n");
        writer.write("   <form method=\"POST\" th:action=\"@{/" + 
                     this._internalName + 
                     "}\" th:object=\"${" + 
                     this._internalName + 
                     "}\" onsubmit=\"return validate(this);\">\n");

        writer.write("      <table>\n");
       
        for (Map.Entry<String, FldGeneric> entry : this._flds.entrySet()) {
            String key = entry.getKey();
            FldGeneric _i = entry.getValue();

            writer.write("         <tr>\n");

            /*
            if (_i.getClass().getSimpleName().equals("Lbl")) {
                writer.write("             <td th:utext=\"#{" + key + "}\"></td>\n");
            }
            */
            
            if (_i.getClass().getSimpleName().equals("FldTxt") || 
                    _i.getClass().getSimpleName().equals("FldRadio") || 
                    _i.getClass().getSimpleName().equals("FldList")
                    ) {
                
                writer.write("             <!-- " + _i.getClass().getSimpleName() + " -->\n");
                writer.write("             <td th:utext=\"#{" + this._internalName+
                        "." + key + "}\"></td>\n");
                
                writer.write("             <td><input type=\"text\" th:field=\"*{" + 
                         _i._internalName + "}\"></td>\n");

                writer.write("         </tr>\n");
            }
        }

        writer.write("      </table>\n");

        writer.close();
        
    }

}

class UiForm extends UiGeneric {
    public void tree() {
        System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
                + this._internalName);
        super.tree();
    }

    public UiForm(String tit) {
        this._titulo = tit;
        this._internalName = Utils.canonical(tit);
    }
}

/*
 * -----------------------------------------------------------------------------
 */
class FldGeneric {

    protected String _texto;
    protected String _internalName;

    public void tree() {
        System.out.println("Ahora comenzamos con ((FldGeneric)) para " + this._internalName);

    }

}

class Tit extends FldGeneric {
    public Tit(String st1) {
        this._texto = st1;
        this._internalName = Utils.canonical(st1);
    }

    public void tree() {
        System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
                + this._internalName);
        super.tree();
    }
}

class SubTit extends FldGeneric {
    public SubTit(String st1) {
        this._texto = st1;
        this._internalName = Utils.canonical(st1);
    }

    public void tree() {
        System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
                + this._internalName);
        super.tree();
    }
}

class Lbl extends FldGeneric {
    public Lbl(String st1) {
        this._texto = st1;
        this._internalName = Utils.canonical(st1);
    }

    public void tree() {
        System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
                + this._internalName);
        super.tree();
    }
}

class FldTxt extends FldGeneric {

    private String _att;

    public FldTxt(String st1, String t) {
        this._texto = st1;
        this._internalName = t;
        this._att = t;
    }

    public void tree() {
        System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
                + this._internalName);
        super.tree();
    }
}

class FldRadio extends FldGeneric {

    public FldRadio(String st1) {
        this._internalName = st1;
    }

    public void tree() {
        System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
                + this._internalName);
        super.tree();
    }
}

class FldList extends FldGeneric {

    public FldList(String st1) {
        this._internalName = Utils.canonical(st1);
    }

    public void tree() {
        System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ") para "
                + this._internalName);
        super.tree();
    }
}

class Btn extends FldGeneric {

    public Btn(String st1) {
        this._texto = st1;
        this._internalName = Utils.canonical(st1);
    }

    public void tree() {
        System.out.println("Comensamos a hacer la pega con las cosas de (" + this.getClass().getName() + ")."
                + this._internalName);
        super.tree();
    }
}

/**************************************************************************************************************/
class Utils {

    static final Pattern DIACRITICS_AND_FRIENDS = Pattern
            .compile("[\\p{InCombiningDiacriticalMarks}\\p{IsLm}\\p{IsSk}]+");

    public static String canonical(String s) {
        String st = "";
//        System.out.println("...s:" + s);
        if (s.trim().length() > 0) {
            st = s.trim().replaceAll("/", " ").replaceAll("_", " ").replaceAll("-", " ").replaceAll("  ", " ");

            st = Normalizer.normalize(st, Normalizer.Form.NFD);
            st = DIACRITICS_AND_FRIENDS.matcher(st).replaceAll("");

            // System.out.println("intentaremos convertir:" + st);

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
                        stx += st.substring(i, i + 1); //.toLowerCase();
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
            // st = st.substring(0, 1).toLowerCase() + st.substring(1);
        }
        // System.out.println("quedamos con:" + st);
        // System.out.println("");
        return st;
    }


        
        

    public static String zeroIz(int n, int l) {
        String ret = "0000000000000000000000000000000";
        ret += String.valueOf(n);
        ret = ret.substring(ret.length() - l);
        return ret;
    }

}

--------------------------------------------------------------------------------------------------------------------------------



package xg;

import java.util.HashMap;
import java.util.Map;

public class Traductor {

    public Map<String, String> _dats = null;
    private String _line = null;

    public Traductor(String _l) {
        if (_l.length() > 0) {
            this._line = _l.trim().replaceAll("\t", " ") + " ";
//            System.out.println("....line:" + _l + "....");
            _dats = new HashMap<String, String>();
        }
    }

    public void procesa() {

        _dats.put("object", _line.substring(0, _line.indexOf(" ")).trim());
        //System.out.println("_object:" + _dats.get("object"));
        
        String _path = getSimpleValue("path");
        String _label = null;

        if (_dats.get("object").equals("radio"))
            System.out.println("radio");
        else 
            _label = getSimpleValue("ui-form,label,title,subtitle,get,click,option");
        
        if (_dats.get("object").equals("get") || 
            _dats.get("object").equals("list") ||
            _dats.get("object").equals("radio")
            ) {
            String _v = getSimpleValue("att,get,label,list");
            String _att = Utils.canonical(_v);
            String _pict = getSimpleValue("pict");
            if (_att != null) _dats.put("att", _att);
            if (_pict != null) _dats.put("pict", _pict);
        }

        if (_path != null) _dats.put("path", _path);
        if (_label != null) _dats.put("label", _label);
//        if (_dats.get("object").equals("get")) {
//        }

    }

    private String getSimpleValue(String _kk) {
        String _r = null;
        String[] _ks = _kk.split(",");
        boolean swFound = false;
        for (int i = 0; i < _ks.length; i++) {
            int pChar = _line.indexOf(_ks[i]);
            // System.out.println("pChar ["+pChar+"]");
            if (pChar >= 0) {
                swFound = true;
                /* Resto del texto despues de la llave */
                String tProc = _line.substring(pChar + _ks[i].length() + 1).trim() + " ";
                int sSpac = tProc.indexOf(" ");
                if (sSpac < 0) {
                    sSpac = tProc.length();
                }
                // System.out.println("tProc ["+tProc+"]");
                // System.out.println("sSpac ["+sSpac+"]");
                /*
                 * Revisamos si el parametro tiene alguna comilla hasta el siguiente espacio en
                 * blanco
                 */
                if (tProc.substring(0, sSpac).indexOf("\"") >= 0) {
                    // System.out.println("tiene comillas. Buscamos en [" + tProc.substring(sSpac) +
                    // "]");
                    int piComi = tProc.indexOf("\"") + 1;
                    _r = tProc.substring(piComi, sSpac + tProc.substring(sSpac).indexOf("\""));
                } else {
                    // System.out.println("no tiene comillas");
                    _r = tProc.substring(0, tProc.indexOf(" "));
                }
            } else {
                swFound = false;
            }
            if (swFound && _r != null && !_r.equals("")) {
                //System.out.println("===>Encontrado:" + _ks[i] + "[" + _r + "]");
                break;
            } else {
                swFound = false;
//                System.out.println("   >No Encontrado:" + _ks[i] + "[" + _r + "]");
            }
        }
        return _r;
    }
    /*
     * public Traductor2(String line) { String[] _dats = line.split("\\|"); String o
     * = _dats[0].trim(); if (o.equals("env")) { _env = new Env(); } if
     * (o.equals("web-model")) { _env._wmod.set_filePath(_dats[1]); } if
     * (o.equals("web-view")) { _env._wvie.set_filePath(_dats[1]); } if
     * (o.equals("web-controller")) { _env._wcon.set_filePath(_dats[1]); } if
     * (o.equals("web-messages")) { _env._wmes.set_filePath(_dats[1]); }
     * 
     * if (o.equals("ui-form")) { _ui = new UiForm(_dats[1].trim());
     * this._uis.put(_ui._internalName, _ui); this._nTit = 1; this._nStit = 1;
     * this._nTxt = 1; }
     * 
     * if (o.equals("tit")) { Tit t = new Tit(_dats[1].trim()); _ui._flds.put("tit."
     * + Utils.zeroIz(this._nTit++, 2), t); }
     * 
     * if (o.equals("subtit")) { SubTit st = new SubTit(_dats[1].trim());
     * _ui._flds.put("subtit." + Utils.zeroIz(this._nStit++, 2), st); } if
     * (o.equals("lbl")) { Lbl lb = new Lbl(_dats[1].trim()); _ui._flds.put("txt." +
     * Utils.zeroIz(this._nTxt++, 3), lb); } if (o.equals("fld-txt")) { FldTxt tx =
     * new FldTxt(_dats[1].trim(), _dats[2].trim()); _ui._flds.put(tx._internalName,
     * tx); } if (o.equals("fld-radio")) { FldRadio ra = new
     * FldRadio(_dats[1].trim(), _dats[2].trim()); _ui._flds.put(ra._internalName,
     * ra); } if (o.equals("fld-list")) { FldList li = new FldList(_dats[1].trim(),
     * _dats[2].trim()); _ui._flds.put(li._internalName, li); } if
     * (o.equals("btn-ac")) { Btn bt = new Btn(_dats[1].trim());
     * _ui._flds.put(bt._internalName, bt); } }
     */

}




--------------------------------------------------------------------------------------------------------------------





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




----------------------------------------------------------------------------------------------



env
   web-model            path=C:\_GUIAS\otros\workspaceEqfSamples\efc-dcm-guias-web\src\main\java\cl\equifax\dicom\guias\web\model
   web-view                path=C:\_GUIAS\otros\workspaceEqfSamples\efc-dcm-guias-web\src\main\resources\templates
   web-controller         path=C:\_GUIAS\otros\workspaceEqfSamples\efc-dcm-guias-web\src\main\java\cl\equifax\dicom\guias\web\controller
   web-messages            path=C:\_GUIAS\otros\workspaceEqfSamples\efc-dcm-guias-web\src\main\resources\i18n
   
   
ui-form     "Dcm Guias"

    title         "Sr(a) {0} Bienvenido al sitio Dcm quiax." 
    subtitle     "Seleccione el criterio de Búsqueda:"

ui-form     "Buscar por Dirección"

    subtitle     "Ingrese los datos de la dirección y presione botón consultar" 
    get     "Ciudad"     pict=list(int,varchar(50))
    get     "Comuna"     pict=list(int,varchar(50))
    get     "Calle"     pict=varchar(50)
    label     "Altura"
    get     "Desde"     pict=varchar(10)
    get     "Hasta"     pict=varchar(10)

    label     "N° Propiedad"
    get     "Casa/Depto/Otro*"         att=numPropiedad     pict=varchar(10)
    
    click     "Consultar"
    label     "(*) Opcional"
    
ui-form     "Búscar por Teléfono"

    radio     get=tipoFono             pict=char(1)
            option "Red Fija"
            option "Celular"
            
    list     "Código Área"             pict=list(char(2),char(2))
    get     "Teléfono"                 pict=varchar(15)
    
    click     "Consultar"

ui-form     "Búscar por Rut/Nombre"

    label    "Por Rut"
    
    radio     get=tipoBusqueda         pict=char(1)
            option "Rut"
            option "Persona"
            option "Empresa"
            
    get        "Rut"                     pict=varchar(15)
    click     "Persona"
    click     "Empresa"
    

