xsltproc_exe = find_program('xsltproc', required : get_option('man'))
want_man = (get_option('man').enabled() or get_option('man').auto()) and xsltproc_exe.found()
xsltproc_flags = [
        '--nonet',
        '--xinclude',
        '--stringparam', 'version', '@0@'.format(meson.project_version()),
        '--path',
	'--nonet',
	'http://docbook.sourceforge.net/release/xsl/current/manpages/docbook.xsl']

xslt_cmd = [xsltproc_exe, '-o', '@OUTPUT0@'] + xsltproc_flags

mandir8 = get_option('mandir') /'man8'

if xsltproc_exe.found()
pam_config_8_xml = custom_target('pam-config.8.xml',
        input: [pam_config_exe, 'pam-config.8.xml-header', 'pam-config.8.xml-footer'],
        output: 'pam-config.8.xml',
        command: ['sh', '-c',
                  'cat "$2" > "$4" && "./$1" --xmloutput >> "$4" && cat "$3" >> "$4"',
                  'sh', '@INPUT0@', '@INPUT1@', '@INPUT2@', '@OUTPUT@'])

custom_target('pam-config.8',
              input : pam_config_8_xml,
              output : 'pam-config.8',
              command : xslt_cmd + ['@INPUT@'],
              install : want_man,
              install_dir : mandir8)
endif
