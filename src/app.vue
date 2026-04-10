<template>
  <div class="example" style="padding: 24px; display: flex; flex-direction: column; align-items: stretch; width: 100%;">
    <vuci-typed-section ref="typedSection" :uci-config="configuration" type="interface" :columns="columns" :key="counter">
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
        <a-button style="margin-right: 10px;" type="primary" @click="showModal(s)">Edit</a-button>
        <a-button style="margin-right: 10px;" type="danger" @click="handleDelete(s['.name'])">Delete</a-button>
      </template>
    </vuci-typed-section>

    <a-form>
      <a-form-item label="Interface name">
        <a-input v-model:value="newInterfaceName" />
        <a-button type="primary" @click="handleCreateInterface(newInterfaceName)">Create</a-button>
      </a-form-item>
    </a-form>

    <modal :configuration="configuration" :isModalOpen="isModalOpen" :selectedInterfaceName="selectedInterfaceName" @close="hideModal" @apply="reload" />

  </div>
</template>

  <script>
  import modal from './modal.vue'

  export default {
    components: {
      modal
    },
    data() {
      return {
        isModalOpen: false,
        selectedInterfaceName: null,
        newInterfaceName: '',
        configuration: 'vuci_components_task',
        counter: 0,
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

      async handleCreateInterface(name) {
        if (!name) {
          this.$message.error('Interface name cannot be empty');
          return;
        }

        if (name.match(/^[a-zA-Z0-9_]+$/) === null) {
          this.$message.error('Interface name can only contain letters, numbers, and underscores');
          return;
        }

        if(this.$uci.sections(this.configuration, 'interface').find(s => s['.name'] === name)) {
          this.$message.error('Interface with this name already exists');
          return;
        }
        
        this.$uci.add(this.configuration, 'interface', name)
        this.$uci.set(this.configuration, name, 'name', name)
        this.$uci.set(this.configuration, name, 'proto', 'static')
        
        try {
          await this.$uci.save();
          await this.$uci.apply();
          this.newInterfaceName = '';
          this.$message.success('Interface created');
          this.showModal({ '.name': name });
          this.reload();
        } catch (err) {
          this.$message.error('Failed to create interface: ' + err.message);
        }
      },

      handleDelete(id) {
        this.$confirm({
          title: 'Are you sure you want to delete this interface?',
          content: 'This action cannot be undone.',
          onOk: () => {
            this.$uci.del(this.configuration, id);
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
        this.counter += 1;
      },
    }
  }
</script>

<style>
button {
  border-radius: 0 !important;
}

a, .ant-pagination-item, .ant-pagination-prev, .ant-pagination-next {
  border-radius: 0 !important;
}
</style>