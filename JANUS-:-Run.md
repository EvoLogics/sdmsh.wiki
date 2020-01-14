== janus-c configuration for signal transmission ==
{{{
$ cat > txcfg.ini << EOF
--pset-file etc/parameter_sets.csv
--pset-id 1
--stream-driver tcp
--stream-driver-args listen:127.0.0.1:9999
--stream-fs 62500
--stream-format S16
EOF

}}}

== janus-c configuration for signal reception ==
{{{
cat > rxcfg.ini << EOF
--pset-file etc/parameter_sets.csv
--pset-id 1
--stream-driver tcp
--stream-driver-args listen:127.0.0.1:9998
--stream-fs 62500
--stream-format S16
EOF

}}}

{{{
$ sdmsh/> echo "config 30 0 3 0" | ./sdmsh 211 -f -
tx cmd CONFIG: 1 samples 
rx cmd REPORT:  CONFIG done
}}}

{{{
$ janus-c/> ./janus-rx --config-file rxcfg.ini
}}}

Here the **janus-rx** is waiting for TCP client to start signal reception.

Use **--rx-once** option, if you need to stop running the **janus-rx** after a successful demodulation.

{{{
$ sdmsh/> echo "rx 0 tcp:connect:127.0.0.1:9998 raw:rx.raw" | ./sdmsh 211 -f -
tx cmd RX    : 0 samples 
rx cmd RX    :           
rcv 270328 samples
}}}
At this point the **sdmsh** is storing the data in rx.raw and pass them to the **janus-rx**, the **janus-rx** does the JANUS signal processing.
{{{
$ janus-c/> ./janus-tx --config-file txcfg.ini
}}}

Here the **janus-tx** is waiting for TCP client to start signal transmission.
{{{
$ sdmsh/> echo "tx 102400 tcp:connect:127.0.0.1:9999" | ./sdmsh 163 -f -
}}}

After running the command JANUS signal transmission start using the **sdmsh**