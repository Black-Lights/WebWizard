<!--ChatBOT Light-->

<template>
  <div>
    <!-- Chat Bot Button -->
    <v-btn @click="openChat" icon large class="chatbot-btn">
      <img
        src="/cb.png"
        alt="Chatbot Icon"
        :style="{ width: iconSize, height: iconSize }"
      />
    </v-btn>
    <!--    -->
    <!--    <v-btn @click="openChat" icon large class="chatbot-btn">-->
    <!--      <v-icon :size="iconSize" :color="iconColor">mdi-chat</v-icon>-->
    <!--    </v-btn>-->

    <v-dialog
      v-model="isChatOpen"
      persistent
      max-width="500px"
      scrollable
      :style="popupStyle"
    >
      <v-card class="chatbot">
        <v-card-title class="chatbot-header">
          Light
          <v-spacer></v-spacer>
          <v-btn icon @click="resetChat" color="black">
            <v-icon>mdi-refresh</v-icon>
          </v-btn>
          <v-btn icon @click="closeChat" color="error">
            <v-icon>mdi-close</v-icon>
          </v-btn>
        </v-card-title>
        <v-card-text>
          <v-list class="chatbox" ref="chatbox">
            <v-list-item
              v-for="(message, index) in messages"
              :key="index"
              :class="
                message.type === 'outgoing' ? 'chat-outgoing' : 'chat-incoming'
              "
            >
              <v-list-item-content>
                <v-list-item-title
                  v-html="message.type === 'outgoing' ? 'User' : 'Light'"
                  class="message-title"
                ></v-list-item-title>
                <v-list-item-title
                  v-html="message.content"
                  class="message-content"
                ></v-list-item-title>
              </v-list-item-content>
            </v-list-item>
            <v-list-item v-if="isTyping" class="chat-incoming">
              <v-list-item-content>
                <v-list-item-title class="message-title"
                  >Light</v-list-item-title
                >
                <v-list-item-title class="message-content"
                  >...</v-list-item-title
                >
              </v-list-item-content>
            </v-list-item>
          </v-list>
        </v-card-text>
        <v-card-actions>
          <v-text-field
            color="#afeeee"
            v-model="userMessage"
            label="Type a message..."
            outlined
            @keyup.enter="sendMessage"
            class="message-input"
          ></v-text-field>
          <v-btn @click="sendMessage" color="#afeeee" class="send-button"
            >Send</v-btn
          >
        </v-card-actions>
      </v-card>
    </v-dialog>
  </div>
</template>

<!--Script for ChaBot-->
<script>
export default {
  data() {
    return {
      userMessage: "",
      messages: JSON.parse(localStorage.getItem("chatMessages")) || [],
      isChatOpen: false,
      iconSize: "100px", // Customize icon size
      iconColor: "#afeeee", // Customize icon color
      isTyping: false,
    };
  },
  computed: {
    popupStyle() {
      return {
        position: "absolute",
        ...this.popupPosition,
      };
    },
  },
  methods: {
    openChat() {
      this.isChatOpen = true;
      if (this.messages.length === 0) {
        this.sendInitialMessage();
      }
      this.scrollToBottom();
    },
    closeChat() {
      this.isChatOpen = false;
      this.saveMessages();
    },
    sendMessage() {
      if (this.userMessage.trim() === "") return;
      this.messages.push({ type: "outgoing", content: this.userMessage });
      this.scrollToBottom();
      this.generateResponse();
      this.userMessage = ""; // Clear input after sending message
    },
    generateResponse() {
      // The call to OpenAI runs in a Netlify Function (netlify/functions/chat.js), which holds
      // the API key and the fixed prompt, so neither is sent to the browser.
      fetch("/.netlify/functions/chat", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ message: this.userMessage }),
      })
        .then((response) => {
          if (!response.ok) {
            throw new Error("Network response was not ok");
          }
          return response.json();
        })
        .then((data) => {
          const responseMessage = data.reply;
          this.simulateTypingEffect(responseMessage);
        })
        .catch((error) => {
          console.error("Error fetching OpenAI response:", error.message);
          this.messages.push({
            type: "incoming",
            content: "Oops! Something went wrong. Please try again!",
          });
          this.scrollToBottom();
        });
    },
    simulateTypingEffect(text) {
      this.isTyping = true;
      let currentIndex = 0;
      const interval = setInterval(() => {
        if (currentIndex < text.length) {
          if (currentIndex === 0) {
            this.messages.push({
              type: "incoming",
              content: text.charAt(currentIndex),
            });
          } else {
            this.messages[this.messages.length - 1].content +=
              text.charAt(currentIndex);
          }
          currentIndex++;
          this.scrollToBottom();
        } else {
          clearInterval(interval);
          this.isTyping = false;
        }
      }, 10); // Adjust typing speed here
    },
    sendInitialMessage() {
      this.simulateTypingEffect("Hi! How can I assist you today?");
      this.scrollToBottom();
    },
    scrollToBottom() {
      this.$nextTick(() => {
        const chatbox = this.$refs.chatbox;
        chatbox.scrollTop = chatbox.scrollHeight;
      });
    },
    saveMessages() {
      localStorage.setItem("chatMessages", JSON.stringify(this.messages));
    },
    resetChat() {
      this.messages = [];
      this.saveMessages();
    },
  },
  watch: {
    messages: {
      handler: "saveMessages",
      deep: true,
    },
  },
};
</script>

<!--Style For ChatBot-->

<style scoped>
.chatbot-btn {
  position: fixed;
  bottom: 150px;
  right: 40px;
}

.chatbot {
  width: 100%;
}

.chat-outgoing {
  text-align: right;
  margin-bottom: 10px;
}

.chat-incoming {
  text-align: left;
  margin-bottom: 10px;
}

.message-content {
  white-space: pre-wrap; /* Ensures that the text wraps properly */
}

.v-card-actions {
  display: flex;
  align-items: center;
}

.message-input {
  flex: 1; /* Ensures that the input takes up available space */
}

.send-button {
  color: black;
  margin-left: 10px; /* Adds some space between the input and the button */
  margin-bottom: 28px;
}

.message-title {
  font-weight: bold;
  margin-bottom: 5px;
}

/* Added styles for chatbot header */
.chatbot-header {
  background-color: #f6f6f8; /* Changed to 'Lavender' color  */
  color: black; /* Text color */
  display: flex;
  align-items: center;
  justify-content: space-between;
}

@media (max-width: 600px) {
  .chatbot-btn {
    position: fixed;
    bottom: 100px;
    right: 50px;
  }
}
</style>
