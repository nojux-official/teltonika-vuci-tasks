<template>
  <div class="example" style="padding: 24px; display: flex; flex-direction: column; align-items: stretch; width: 100%;">
    <vuci-typed-section ref="typedSection" uci-config="vuci_components_task" type="interface" :columns="columns">
      <template #name="{ s }">
        {{ s.name }}
      </template>

      <template #address="{ s }">
        {{ s.address }}
      </template>

      <template #netmask="{ s }">
        {{ s.netmask }}
      </template>

      <template #action="{ s }">
        <a-button size="small" @click="showModal(s)">Edit</a-button>
        <a-button size="small" danger @click="handleDelete(s['.name'])">Delete</a-button>
      </template>
    </vuci-typed-section>


    <a-modal :title="'Editing ' + selectedInterfaceName" v-model="isModalOpen" :width="800">
      <vuci-form uci-config="vuci_components_task" ref="formRef">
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

      <template #footer />
        
    </a-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isModalOpen: false,
      modalValues: {},
      selectedInterfaceName: null,
      name: '',
      page: 1,
      totalPages: 1
    };
  },

  computed: {
    columns() {
      return [
        {
          name: 'name',
          label: 'Interface name'
        },
        {
          name: 'address',
          label: 'Address'
        },
        {
          name: 'netmask',
          label: 'Netmask'
        },
        {
          name: 'action',
          label: 'Actions',
          width: 200
        }
      ]
    },
  },
  methods: {
    async showModal(s) {
      const interfaceName = s['.name'];

      this.selectedInterfaceName = interfaceName;
      this.isModalOpen = true;

    },

    hideModal() {
      this.isModalOpen = false;
    },

    handleProtoChange(id, self) {
      const proto = self.vuciForm.form[`${id}_proto`]
      
      if (proto === 'dhcp') {
        this.$uci.set('vuci_components_task', id, 'address', undefined)
        this.$uci.set('vuci_components_task', id, 'netmask', undefined)
        this.$uci.set('vuci_components_task', id, 'gateway', undefined)
        this.$uci.set('vuci_components_task', id, 'dns', [])
      }
    },

    handleReject() {
      this.isModalOpen = false;
      this.reload();
    },

    handleDelete(id) {
      this.$confirm({
        title: 'Are you sure you want to delete this interface?',
        content: 'This action cannot be undone.',
        onOk: () => {
          this.$uci.del('vuci_components_task', id);
          this.$uci.save().then(() => {
            return this.$uci.apply();
          }).then(() => {
            this.$message.success('Interface deleted successfully');
            return this.reload();
          }).catch(err => {
            this.$message.error('Failed to delete interface: ' + err.message);
          });
        }
      });
    },

    reload() {
      delete this.$uci.state.values['vuci_components_task'];
      return this.$uci.load('vuci_components_task').then(() => {
        this.$refs.typedSection.load();
      });
    },
  }
}
</script>
