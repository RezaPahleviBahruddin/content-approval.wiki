Example of using assets helper

* on the controller include the assets helper `$this->load->helper('assets');`
* on the view just echo the name of asset files

Example

CSS Asset
`echo css_asset('file_name.css');`

JS Asset
`echo js_asset('file_name.js')`