---
version: 5
#:merge_behavior: deeper
#:backends:
#  - yaml
:hierarchy:
  ## entos has been depreciated. Hiera is now divided amongst IFS/ITS.
  - name: "common"
#    lookup_key: eyaml_lookup_key
    paths:
     #- "entos/%{::entos_stage}/base"
     - "IFS/%{::entos_stage}/base"
     - "ITS/%{::entos_stage}/base"
     #- "entos/%{::entos_stage}/profiles/%{::entos_profile}"
     - "IFS/%{::entos_stage}/profiles/%{::entos_profile}"
     - "ITS/%{::entos_stage}/profiles/%{::entos_profile}"
     #- "entos/%{::entos_stage}/profiles/groups/business_it_common/%{::entos_business_it_common}"
     - "IFS/%{::entos_stage}/profiles/groups/business_it_common/%{::entos_business_it_common}"
     - "ITS/%{::entos_stage}/profiles/groups/business_it_common/%{::entos_business_it_common}"
     #- "entos/%{::entos_stage}/profiles/groups/datacenter_common/%{::entos_datacenter_common}"
     - "IFS/%{::entos_stage}/profiles/groups/datacenter_common/%{::entos_datacenter_common}"
     - "ITS/%{::entos_stage}/profiles/groups/datacenter_common/%{::entos_datacenter_common}"
     #- "entos/%{::entos_stage}/profiles/groups/engineering_common/%{::entos_engineering_common}"
     - "IFS/%{::entos_stage}/profiles/groups/engineering_common/%{::entos_engineering_common}"
     - "ITS/%{::entos_stage}/profiles/groups/engineering_common/%{::entos_engineering_common}"
     #- "entos/%{::entos_stage}/profiles/groups/lab_common/%{::entos_lab_common}"
     - "IFS/%{::entos_stage}/profiles/groups/lab_common/%{::entos_lab_common}"
     - "ITS/%{::entos_stage}/profiles/groups/lab_common/%{::entos_lab_common}"
     #- "entos/%{::entos_stage}/profiles/groups/managed_common/%{::entos_managed_common}"
     - "IFS/%{::entos_stage}/profiles/groups/managed_common/%{::entos_managed_common}"
     - "ITS/%{::entos_stage}/profiles/groups/managed_common/%{::entos_managed_common}"
     #- "entos/%{::entos_stage}/profiles/groups/non_dmz/%{::entos_non_dmz}"
     - "IFS/%{::entos_stage}/profiles/groups/non_dmz/%{::entos_non_dmz}"
     - "ITS/%{::entos_stage}/profiles/groups/non_dmz/%{::entos_non_dmz}"
     #- "entos/%{::entos_stage}/os/%{::osfamily}/%{::operatingsystem}/%{::operatingsystemrelease}"
     #- "entos/%{::entos_stage}/os/%{::osfamily}/%{::operatingsystem}"
     #- "entos/%{::entos_stage}/os/%{::osfamily}"
     - "IFS/%{::entos_stage}/os/%{::osfamily}/%{::operatingsystem}/%{::operatingsystemrelease}"
     - "IFS/%{::entos_stage}/os/%{::osfamily}/%{::operatingsystem}"
     - "IFS/%{::entos_stage}/os/%{::osfamily}"
     - "ITS/%{::entos_stage}/os/%{::osfamily}/%{::operatingsystem}/%{::operatingsystemrelease}"
     - "ITS/%{::entos_stage}/os/%{::osfamily}/%{::operatingsystem}"
     - "ITS/%{::entos_stage}/os/%{::osfamily}"
     #- "entos/%{::entos_stage}/virtual/%{::virtual}"
     - "IFS/%{::entos_stage}/virtual/%{::virtual}"
     - "ITS/%{::entos_stage}/virtual/%{::virtual}"
     #- "entos/%{::entos_stage}/options/template/%{::entos_template}"
     - "IFS/%{::entos_stage}/options/template/%{::entos_template}"
     - "ITS/%{::entos_stage}/options/template/%{::entos_template}"
     #- "entos/%{::entos_stage}/options/container/%{::entos_container}"
     - "IFS/%{::entos_stage}/options/container/%{::entos_container}"
     - "ITS/%{::entos_stage}/options/container/%{::entos_container}"
     #- "entos/%{::entos_stage}/common"
     - "IFS/%{::entos_stage}/common"
     - "ITS/%{::entos_stage}/common"

#:yaml:
defaults:
 datadir: '/usr/share/flats/environments/%{environment}/hieradata'
 data_hash: yaml_data
