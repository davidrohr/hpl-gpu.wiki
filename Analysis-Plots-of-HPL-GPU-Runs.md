The hpl-gpu repository contains a small set of utility scripts to create some analysis plots. The files are contained in [tools/plots](<https://github.com/davidrohr/hpl-gpu/tree/master/tools/plots>).

The scripts can create a set of analysis plots based on HPL output logs, power consumption logs, and temperature logs. The analysis has the following requirements:
* It needs to run `bash` scripts and have access to standard linux tools like `grep` and `sed`.
* It requires *php*.
* It requires *gnuplot*.

In order to run the analysis, place you log files in a subdirectory of `tools/plots`, e.g. `tools/plots/user_data_dir`. HPL log files must have a `.log` extension, power log files must have `.power` extension, and temperature log files `.temp` extension. HPL_CONFIG_VERBOSE level must be set to 3 or higher to produce the output. You can then start the analysis via (using above path):
<pre>
cd $HOME/hpl-gpu/tools/plots/user_data_dir
../run.sh
</pre>

The repository contains a set of example data in [tools/plots/sample_data_dir](<https://github.com/davidrohr/hpl-gpu/tree/master/tools/plots/sample_data_dir>).
