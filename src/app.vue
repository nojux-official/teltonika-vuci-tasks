<template>
  <div class="example" style="padding: 24px; display: flex; flex-direction: column; align-items: stretch; width: 100%;">
    <vuci-typed-section
      ref="typedSection"
      uci-config="vuci_components_task"
      type="interface"
      :columns="columns"
    >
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

    

    <a-modal
      v-model="isModalOpen"
      :title="'Edit ' + (modalValues.name || '')"
      @ok="handleSave"
      @cancel="handleReject"
    >
      <vuci-form v-if="isModalOpen" :key="selectedInterfaceName" uci-config="vuci_components_task_form">
        <vuci-typed-section type="interface" :anonymous="false" :addremove="false" :collapsible="false" :expanded="true" v-slot="{ s: slot }">
          <vuci-form-item-input :uci-section="slot" label="Interface name" name="name" rules="required"/>
          <vuci-form-item-input :uci-section="slot" label="IP address" name="address" rules="ipaddr"/>
          <vuci-form-item-input :uci-section="slot" label="Netmask" name="netmask" rules="netmask4"/>
          <vuci-form-item-input :uci-section="slot" label="Gateway" name="gateway" rules="ipaddr"/>
          <vuci-form-item-input :uci-section="slot" label="DNS" name="dns" rules="ipaddr"/>
        </vuci-typed-section>
      </vuci-form>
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
    columns () {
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
      
      delete this.$uci.state.values['vuci_components_task_form'];
      
      this.$uci.state.values['vuci_components_task_form'] = {
        [interfaceName]: { ...s }
      };

      return this.$uci.load('vuci_components_task_form').then(() => {
        this.selectedInterfaceName = interfaceName;
        this.isModalOpen = true;
      });
    },

    handleSave() {
      const interfaceName = this.selectedInterfaceName;
      const formData = this.$uci.get('vuci_components_task_form');
      const editedSection = formData[interfaceName];

      if (!editedSection) {
        this.$message.error('Form data not found');
        return;
      }

      this.$uci.set('vuci_components_task', interfaceName, 'name', editedSection.name);
      this.$uci.set('vuci_components_task', interfaceName, 'address', editedSection.address);
      this.$uci.set('vuci_components_task', interfaceName, 'netmask', editedSection.netmask);
      this.$uci.set('vuci_components_task', interfaceName, 'gateway', editedSection.gateway);
      this.$uci.set('vuci_components_task', interfaceName, 'dns', editedSection.dns);

      this.$uci.save().then(() => {
        return this.$uci.apply();
      }).then(() => {
        delete this.$uci.state.values['vuci_components_task_form'];
        this.$message.success('Interface updated successfully');
        this.isModalOpen = false;
        return this.reload();
      }).catch(err => {
        this.$message.error('Failed to update interface: ' + err.message);
      });
    },

    handleReject() {
      delete this.$uci.state.values['vuci_components_task_form'];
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
