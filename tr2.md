package xg;

import java.util.HashMap;
import java.util.Map;

public class Traductor {

	public Map<String, String> _dats = null;
	private String _line = null;

	public Traductor(String _l) {
		if (_l.length() > 0) {
			this._line = _l.trim().replaceAll("\t", " ") + " ";
			_dats = new HashMap<String, String>();
		}
	}

	public void procesa() {

		_dats.put("object", _line.substring(0, _line.indexOf(" ")).trim());
		
		String _path = getSimpleValue("path");
		String _label = null;

		if (!_dats.get("object").equals("radio"))
			_label = getSimpleValue("ui-form,label,title,subtitle,get,click,option");
		
		if (_dats.get("object").equals("get") || 
			_dats.get("object").equals("list") ||
			_dats.get("object").equals("radio")
			) {
			String _v 		= getSimpleValue("att,get,label,list");
			String _att 	= Utils.canonical(_v);
			String _type 	= getSimpleValue("type");
			String _valid 	= getSimpleValue("valid");
			if (_att != null) _dats.put("att", _att);
			if (_type != null) _dats.put("pict", _type);
			if (_valid != null) _dats.put("valid", _valid);
		}

		if (_path != null) _dats.put("path", _path);
		if (_label != null) _dats.put("label", _label);

	}

	private String getSimpleValue(String _kk) {
		String _r = null;
		String[] _ks = _kk.split(",");
		boolean swFound = false;
		for (int i = 0; i < _ks.length; i++) {
			int pChar = _line.indexOf(_ks[i]);
			if (pChar >= 0) {
				swFound = true;
				/* Resto del texto despues de la llave */
				String tProc = _line.substring(pChar + _ks[i].length() + 1).trim() + " ";
				int sSpac = tProc.indexOf(" ");
				if (sSpac < 0) {
					sSpac = tProc.length();
				}
				/*
				 * Revisamos si el parametro tiene alguna comilla hasta el siguiente espacio en
				 * blanco
				 */
				if (tProc.substring(0, sSpac).indexOf("\"") >= 0) {
					int piComi = tProc.indexOf("\"") + 1;
					_r = tProc.substring(piComi, sSpac + tProc.substring(sSpac).indexOf("\""));
				} else {
					_r = tProc.substring(0, tProc.indexOf(" "));
				}
			} else {
				swFound = false;
			}
			if (swFound && _r != null && !_r.equals("")) {
				break;
			} else {
				swFound = false;
			}
		}
		return _r;
	}

}
