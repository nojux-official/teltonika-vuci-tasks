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



    <a-modal v-model="isModalOpen" :title="'Edit ' + (modalValues.name || '')" >
      <vuci-form v-if="isModalOpen" ref="formRef" uci-config="vuci_components_task">
        <vuci-named-section type="interface" :name="selectedInterfaceName" :card="false" :anonymous="false"
          :addremove="false" :collapsible="false" :expanded="true" v-slot="{ s: slot }">
          <vuci-form-item-input :uci-section="slot" label="Interface name" name="name" rules="required" />
          <vuci-form-item-input :uci-section="slot" label="IP address" name="address" rules="ipaddr" />
          <vuci-form-item-input :uci-section="slot" label="Netmask" name="netmask" rules="netmask4" />
          <vuci-form-item-input :uci-section="slot" label="Gateway" name="gateway" rules="ipaddr" />
          <vuci-form-item-input :uci-section="slot" label="DNS" name="dns" rules="ipaddr" />
        </vuci-named-section>
      </vuci-form>
      <a-button @click="debug">
        Debug
      </a-button>

      <template #footer>
        <a-button @click="hideModal">Cancel</a-button>
        <a-button type="primary" @click="handleSave">Save</a-button>
      </template>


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

      if (!this.$uci.state.values['vuci_components_task']) {
        await this.$uci.load('vuci_components_task');
      }
      await this.$nextTick();

      this.selectedInterfaceName = interfaceName;
      this.isModalOpen = true;

    },

    hideModal() {
      this.isModalOpen = false;
    },

    async debug() {
      const formRef = this.$refs.formRef;
      const fields = formRef.fields;

      console.log('=== FORM FIELDS DEBUG ===');
      for (const [prop, field] of Object.entries(fields)) {
        console.log(`Field: ${prop}`);
        console.log(`  Initial value:`, field.initialValue);
        console.log(`  Current model:`, field.model);
        console.log(`  Changed:`, field.changed());
        console.log(`  Config:`, field.config);
        console.log(`  SID:`, field.sid);
        console.log('---');
      }
    },

    async handleSave() {
      try {
        await this.$refs.formRef.save();
        await this.$uci.save();
        await this.$uci.apply();
        this.$message.success('Interface updated successfully');
        this.hideModal();
        this.reload();
      } catch (err) {
        this.$message.error('Failed to save interface: ' + err.message);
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
