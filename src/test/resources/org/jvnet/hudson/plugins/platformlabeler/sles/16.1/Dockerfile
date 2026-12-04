FROM registry.suse.com/bci/bci-base:16.1
RUN set -euo pipefail; \
    zypper -n install lsb-release; \
    zypper -n clean -a ; \
    rm -rf /var/log/{lastlog,tallylog,zypper.log,zypp/history,YaST2}
