<script setup lang="ts">

import {computed, type ComputedRef, type Ref, ref} from "vue";
import {useTokenStore} from "@/stores/token";
import {useAccountStore} from "@/stores/account";
import {annotateDocument, uploadDocument} from "@/util";
import ReferencesEditor from "@/components/document/ReferencesEditor.vue";
import AnnotationsEditor from "@/components/document/AnnotationsEditor.vue";
import type {IAnnotation, IDocumentReference, IFileMeta} from "@/interfaces";
import TagListInput from "@/components/document/TagListInput.vue";

const props = defineProps<{
  fs: string,
  category: string,
  requestId: string,
}>()

const emit = defineEmits<{
  reloadDocuments: []
}>()

const token = useTokenStore();
const account = useAccountStore();

const files: Ref<FileList | null> = ref(null);
const fileInput: Ref<any | null> = ref(null);
const fileMetas: Ref<IFileMeta[]> = ref([])

const mandatoryFields: ComputedRef<boolean> = computed(() => {
  return !fileMetas.value.some(value => !value.base_name);
});

const basename = (filename: string) => filename.substring(0, filename.lastIndexOf('.'));

const onFileSelected = (x: Event) => {
  const element = x.target as HTMLInputElement;
  if (element.files) {
    files.value = element.files;
    fileMetas.value = [...element.files].map(value => ({
      filename: value.name,
      base_name: basename(value.name),
      error: null,
      success: null,
      tags: "",
      annotateError: null,
      annotateSuccess: null,
      annotations: [],
    }));
  }
}

const uploadAll = () => {
  for (let i = 0; i < fileMetas.value.length; i++) {
    upload(fileMetas.value[i], files.value?.[i])
  }
}
const upload = (fileMeta: IFileMeta, file: File | undefined) => {
  fileMeta.error = null;
  fileMeta.success = null;
  fileMeta.annotateError = null;
  fileMeta.annotateSuccess = null;
  if (file && mandatoryFields.value) {
    const target: IDocumentReference = {
      category: props.category,
      request_id: props.requestId,
      base_name: fileMeta.base_name,
      date_start: null,
      date_end: null,
    }
    uploadDocument(props.fs, file, props.category, fileMeta.base_name, null,
        null, props.requestId, token.token()).catch(reasonPromise => {
      reasonPromise.then((reason: any) => {
        fileMeta.error = 'Ein Fehler beim Hochladen ist aufgetreten: ' + reason;
      });
      return Promise.reject(Promise.resolve('Upload fehlgeschlagen'));
    }).then(() => {
      fileMeta.success = 'Upload erfolgreich';
      files.value = null;
      if (fileInput.value) {
        fileInput.value.value = null;
      }

      if (!account.user?.admin) {
        return;
      }

      const annotationsData = fileMeta.annotations;
      const tagsData = fileMeta.tags.length ? fileMeta.tags.split(',').map(value => value.trim()) : null;
      return annotateDocument(props.fs, target, annotationsData, tagsData, null, null, token.token());
    }).then(() => {
      fileMeta.annotateSuccess = 'Annotation erfolgreich';
      fileMeta.annotations = [];
      fileMeta.tags = '';
      emit('reloadDocuments');
    }).catch(reasonPromise => {
      reasonPromise.then((reason: any) => {
        fileMeta.annotateError = 'Ein Fehler beim Annotieren ist aufgetreten: ' + reason;
      });
    })
  } else {
    fileMeta.error = 'Bitte alle Pflichtfelder ausfüllen!'
  }
}
</script>

<template>
  <div class="card-content mb-5">
    <div class="content">
      <form class="box">
        <details>
          <summary>Neue Dokumente hochladen</summary>


          <div class="field is-horizontal">
            <div class="field-label is-normal">
              <label class="label">Datei</label>
            </div>
            <div class="field-body">
              <div class="field">
                <div class="file is-normal has-name">
                  <label class="file-label">
                    <input class="file-input" type="file" multiple accept=".pdf" ref="fileInput"
                           @change="onFileSelected"/>
                    <span class="file-cta">
                      <span class="file-icon">
                        <i class="fas fa-upload"></i>
                      </span>
                      <span class="file-label"> Datei auswählen… </span>
                    </span>
                    <span class="file-name">{{ files ? [...files].map(value => value.name).join(", ") : "" }}</span>
                  </label>
                </div>
                <p class="help">Maximale Größe pro Datei: 5 MiB. Es ist möglich, mehrere Dateien auf einmal
                  auszuwählen.</p>
              </div>
            </div>
          </div>
          <template v-for="fileMeta in fileMetas" :key="fileMeta.filename">
            <hr>
            <div class="field is-horizontal">
              <div class="field-label is-normal">
                <label class="label">Art/Beschreibung der Datei<br><code>{{ fileMeta.filename }}</code></label>
              </div>
              <div class="field-body">
                <div class="field">
                  <div class="control">
                    <input class="input" type="text" placeholder="Rechnung xyz" v-model="fileMeta.base_name">
                  </div>
                </div>
              </div>
            </div>

            <div class="notification is-success" v-if="fileMeta.success">
              {{ fileMeta.success }}
            </div>
            <div class="notification is-danger" v-if="fileMeta.error">
              {{ fileMeta.error }}
            </div>
            <template v-if="account.user?.admin">

              <TagListInput type="BFSG/VORANKUENDIGUNG" v-model="fileMeta.tags"/>

              <h5>Annotationen</h5>
              <AnnotationsEditor v-model="fileMeta.annotations"/>


              <div class="notification is-success" v-if="fileMeta.annotateSuccess">
                {{ fileMeta.annotateSuccess }}
              </div>
              <div class="notification is-danger" v-if="fileMeta.annotateError">
                {{ fileMeta.annotateError }}
              </div>
            </template>
          </template>
          <button class="button is-primary" @click.prevent="uploadAll">Hochladen</button>
        </details>
      </form>
    </div>
  </div>
</template>

<style scoped>
ul {
  list-style: none;
  margin-left: 0;
}

h5 {
  margin: 1rem 0 .5rem 0;
}

summary {
  cursor: pointer;
}
</style>