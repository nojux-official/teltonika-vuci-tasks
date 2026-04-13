<template>
    <a-modal :title="'Editing ' + selectedInterfaceName" :visible="isModalOpen" @update:visible="handleModalClose" @cancel="handleCancel" >
          <vuci-form :uci-config="configuration" v-if="isModalOpen" @applied="handleApplied">
            <vuci-named-section type="interface" :name="selectedInterfaceName" :anonymous="false" :addremove="false" @change="handleProtoChange"
              :collapsible="false" :expanded="true" v-slot="{ s }" :card="false">
              <vuci-form-item-select :uci-section="s" :label="'Protocol'" name="proto" :options="['static', 'dhcp']" initial="static" required />
              <vuci-form-item-input :uci-section="s" :label="'IP address'" name="address" placeholder="192.168.1.15"
                depend="proto === 'static'" rules="ipaddr" required />
              <vuci-form-item-input :uci-section="s" :label="'Netmask'" name="netmask" placeholder="255.255.255.0"
                depend="proto === 'static'" rules="netmask4" required />
              <vuci-form-item-input :uci-section="s" :label="'Gateway'" name="gateway" placeholder="192.168.1.254"
                depend="proto === 'static'" rules="ipaddr" />
              <vuci-form-item-list :uci-section="s" :label="'DNS'" name="dns" depend="proto === 'static'" rules="ipaddr" />
            </vuci-named-section>
          </vuci-form>
    
          <template #footer>
            <a-button @click="handleCancel">Cancel</a-button>
          </template>
    
        </a-modal>
</template>

<script>

export default {
  data() {
    return {
        
    };
  },
  props: {
    configuration: String,
    isModalOpen: Boolean,
    selectedInterfaceName: String,
  },

  methods: {
    handleProtoChange(id, self) {
      const proto = self.vuciForm.form[`${id}_proto`]
      
      if (proto === 'dhcp') {
        this.$uci.set('vuci_components_task', id, 'address', undefined)
        this.$uci.set('vuci_components_task', id, 'netmask', undefined)
        this.$uci.set('vuci_components_task', id, 'gateway', undefined)
        this.$uci.set('vuci_components_task', id, 'dns', [])
      }else{
        this.$uci.reset()
      }
      
    },
    handleApplied() {
      this.$emit('apply');
      this.$emit('close');
    },
    handleModalClose() {
      this.$emit('close');
    },
    handleCancel() {
      this.$emit('close');
    }
  },
}

</script>

<style>
button {
  border-radius: 0 !important;
}



/* .ant-input, .ant-select-selection {
  text-align: center;
  background-color: lightgray !important;
  text-align: center !important;
  border: unset !important;

} */

</style>