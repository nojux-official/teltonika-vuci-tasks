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
      <vuci-form uci-config="vuci_components_task_form2">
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
    showModal(s) {
      this.modalValues = { ...s };
      this.isModalOpen = true;
    },

    handleSave() {
      const id = this.modalValues['.name'];
      this.$uci.set('vuci_components_task', id, 'name', this.modalValues.name);
      this.$uci.set('vuci_components_task', id, 'address', this.modalValues.address);
      this.$uci.set('vuci_components_task', id, 'netmask', this.modalValues.netmask);
      this.$uci.set('vuci_components_task', id, 'gateway', this.modalValues.gateway);
      this.$uci.set('vuci_components_task', id, 'dns', this.modalValues.dns);

      this.$uci.save().then(() => {
        return this.$uci.apply();
      }).then(() => {
        this.$message.success('Interface updated successfully');
        this.isModalOpen = false;
        return this.reload();
      }).catch(err => {
        this.$message.error('Failed to update interface: ' + err.message);
      });
    },

    handleReject() {
      this.isModalOpen = false;
      this.reload();
    },

    reload() {
      delete this.$uci.state.values['task-components'];
      return this.$uci.load('task-components').then(() => {
        this.$refs.typedSection.load()
      });
    },
  }
}
</script>
