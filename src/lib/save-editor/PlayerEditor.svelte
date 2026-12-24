<script>
    import { tick } from 'svelte';
    import ConfigSection from '../config/ConfigSection.svelte';
    import Modal from '../Modal.svelte';
    import CharacterPortrait from './CharacterPortrait.svelte';
    import { authSession } from '../../core/auth.js';
    import { Actor, ActorNames } from '../../core/savegame/constants.js';

    export let slot;
    export let saving;
    export let onUpdate;
    export let onDelete = async () => false;

    const characters = [Actor.MAMA, Actor.PAPA, Actor.PEPPER, Actor.NICK, Actor.LAURA];
    const letters = [0, 1, 2, 3, 4, 5, 6];
    const fields = [];
    let draft = slot.playerName;
    let startedAtFirst = false;
    let openSection = 'player-name';
    let confirmingDelete = false;
    let deleting = false;
    let lastSlotIdentity = `${slot.slotNumber}:${slot.header?.playerId}:${slot.playerName}`;

    function toggleSection(id) {
        openSection = openSection === id ? null : id;
    }

    // Keep typing responsive while a previous letter is being written.
    $: if (!saving) draft = slot.playerName;
    $: slotIdentity = `${slot.slotNumber}:${slot.header?.playerId}:${slot.playerName}`;
    $: if (slotIdentity !== lastSlotIdentity) {
        lastSlotIdentity = slotIdentity;
        if (!deleting) confirmingDelete = false;
    }

    function focusLetter(event) {
        if (!fields.includes(event.relatedTarget)) startedAtFirst = false;
        event.currentTarget.select();
    }

    function writeName(next) {
        if (!next || next === draft) return;
        draft = next;
        onUpdate({ playerName: next });
    }

    function insert(index, text, paste = false) {
        if (!text || !/^[a-zA-Z]+$/.test(text)) return;
        const start = Math.min(index, draft.length);
        const end = Math.min(start + text.length, letters.length);
        // Overwrite a single cell, including the first. Continuing straight
        // into the second box or pasting replaces the old suffix.
        const replace = paste || text.length > 1 || (startedAtFirst && start === 1);
        const suffix = replace ? '' : draft.slice(end);
        writeName((draft.slice(0, start) + text.toUpperCase() + suffix).slice(0, letters.length));
        fields[Math.min(end, letters.length - 1)]?.focus();
        startedAtFirst = start === 0 && !replace;
    }

    function erase(index, backwards) {
        startedAtFirst = false;
        if (backwards && index >= draft.length) {
            index--;
            fields[index]?.focus();
        }
        writeName(draft.slice(0, index) + draft.slice(index + 1));
    }

    function keydown(index, event) {
        if (event.key === 'ArrowLeft' || event.key === 'ArrowRight') {
            startedAtFirst = false;
            fields[index + (event.key === 'ArrowLeft' ? -1 : 1)]?.focus();
        } else if (event.key === 'Backspace' || event.key === 'Delete') {
            erase(index, event.key === 'Backspace');
        } else {
            return;
        }
        event.preventDefault();
    }

    function beforeInput(index, event) {
        // Enforce one letter per cell here. With maxlength=1, WebKit drops
        // the replacement letter before this event reaches a filled cell.
        event.preventDefault();
        // Touch keyboards can send beforeinput without a corresponding key.
        if (event.inputType === 'deleteContentBackward' || event.inputType === 'deleteContentForward') {
            erase(index, event.inputType === 'deleteContentBackward');
        } else {
            insert(index, event.data);
        }
    }

    function openConfirm() {
        if (saving || deleting) return;
        confirmingDelete = true;
    }

    function closeConfirm() {
        if (deleting) return;
        confirmingDelete = false;
    }

    async function confirmDelete() {
        if (deleting || saving) return;
        deleting = true;
        const ok = await onDelete();
        deleting = false;
        confirmingDelete = false;
        if (ok) {
            openSection = 'player-name';
            await tick();
            document.querySelector('#save-editor .editor-tab[aria-pressed="true"]')?.focus({ preventScroll: true });
        }
    }
</script>

<ConfigSection id="player-name" title="Name" {openSection} {toggleSection}>
    <div class="name-slots" role="group" aria-label="Player name">
        {#each letters as index}
            <input type="text" class="name-slot" value={draft[index] || ''}
                bind:this={fields[index]} aria-label="Letter {index + 1} of 7"
                autocomplete="off" autocapitalize="characters" spellcheck="false"
                onpointerdown={() => startedAtFirst = false}
                onbeforeinput={event => beforeInput(index, event)}
                onkeydown={event => keydown(index, event)}
                onpaste={event => {
                    event.preventDefault();
                    insert(index, event.clipboardData.getData('text').trim(), true);
                }}
                onfocus={focusLetter} />
        {/each}
    </div>
</ConfigSection>
<ConfigSection id="player-character" title="Character" {openSection} {toggleSection}>
    <div class="characters">
        {#each characters as id}
            <button type="button" aria-label={ActorNames[id]} title={ActorNames[id]}
                aria-pressed={slot.header.actorId === id}
                onclick={() => { if (saving || id !== slot.header.actorId) onUpdate({ header: { actorId: id } }); }}>
                <CharacterPortrait {id} selected={slot.header.actorId === id} />
            </button>
        {/each}
    </div>
</ConfigSection>
<ConfigSection id="player-delete" title="Delete Save" {openSection} {toggleSection}>
    <div class="delete-save">
        <p>Permanently remove <strong>{slot.playerName}</strong> from your saved games.</p>
        <button type="button" class="delete-btn" disabled={saving || deleting} onclick={openConfirm}>
            Delete save
        </button>
    </div>
</ConfigSection>

{#if confirmingDelete}
    <Modal title="Delete save" busy={deleting} onClose={closeConfirm}>
        <h2>Delete {slot.playerName}?</h2>
        <p>
            {$authSession
                ? 'This save will be permanently deleted from this device and your account. You can’t undo this.'
                : 'This save will be permanently deleted from this device. You can’t undo this.'}
        </p>
        <button type="button" class="modal-action danger" disabled={deleting} onclick={confirmDelete}>
            {deleting ? 'Deleting…' : 'Delete save'}
        </button>
        <button type="button" class="modal-action" disabled={deleting} onclick={closeConfirm}>Cancel</button>
    </Modal>
{/if}

<style>
    .name-slots, .characters {
        display: flex;
        gap: 4px;
        padding-top: 4px;
        min-width: 0;
    }
    .name-slot {
        width: 36px;
        height: 36px;
        min-width: 0;
        padding: 0;
        text-align: center;
        font-family: inherit;
        font-size: 1em;
        font-weight: bold;
        text-transform: uppercase;
        background: var(--color-bg-input);
        border: 1px solid var(--color-border-medium);
        border-radius: 4px;
        color: var(--color-text-light);
    }
    .name-slot:hover { border-color: var(--color-border-light); }
    .name-slot:focus {
        outline: none;
        border-color: var(--color-primary);
        box-shadow: 0 0 0 2px rgba(255, 204, 0, 0.2);
    }
    .characters button {
        padding: 4px;
        min-width: 0;
        background: var(--color-bg-input);
        border: 2px solid var(--color-border-medium);
        border-radius: 6px;
        cursor: pointer;
    }
    .characters button:hover { border-color: var(--color-border-light); }
    .characters button[aria-pressed="true"] { border-color: var(--color-primary); }
    .delete-save {
        display: flex;
        flex-direction: column;
        align-items: flex-start;
        gap: 12px;
        padding-top: 4px;
    }
    .delete-save p {
        margin: 0;
        font-size: 0.9em;
        line-height: 1.4;
        color: var(--color-text-medium);
        text-align: left;
    }
    .delete-btn {
        padding: 8px 16px;
        background: #ad3232;
        border: 1px solid #dd5454;
        border-radius: 6px;
        color: #fff;
        font-size: 0.85em;
        font-weight: bold;
        cursor: pointer;
        transition: filter 0.2s, border-color 0.2s;
    }
    .delete-btn:hover:not(:disabled) {
        border-color: var(--color-primary);
        filter: brightness(1.12);
    }
    .delete-btn:active:not(:disabled) { transform: scale(0.98); }
    .delete-btn:disabled {
        opacity: 0.5;
        cursor: not-allowed;
    }
    :global(dialog) .modal-action.danger {
        background: #ad3232;
        border-color: #dd5454;
        color: #fff;
    }
    @media (max-width: 400px) {
        .name-slot { width: 32px; height: 32px; }
    }
</style>
