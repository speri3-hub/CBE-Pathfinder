import { useEffect, useRef, useState } from "react";
import { Link } from "@tanstack/react-router";
import { useServerFn } from "@tanstack/react-start";
import { ArrowRight, CalendarDays, MessageCircle, Send, X } from "lucide-react";
import { Image } from "@/components/ui/image";
import { PERRY_IMAGE } from "@/data/assets";
import { useAdvising } from "@/components/advising/AdvisingProvider";
import { askPerry } from "@/lib/perry-chat";

const officeHours = [
  { label: "I'm a transfer student", to: "/transfer" },
  { label: "What does it cost?", to: "/calculator" },
  { label: "Build my plan", to: "/plan" },
];

const quickReplies = [
  "Course selection",
  "Tuition & financial aid",
  "Internships: required or optional?",
  "Degree requirements",
  "Compare programs",
  "Schedule an advisor",
];

export function AskPerry() {
  const { openAdvising } = useAdvising();
  const [open, setOpen] = useState(false);
  const [draft, setDraft] = useState("");
  const [messages, setMessages] = useState([
    {
      role: "perry",
      text: "Hi, I'm Perry. Ask me anything about the College of Business and Economics: programs, transfer, cost, internships or advising.",
      links: [],
    },
  ]);
  const [thinking, setThinking] = useState(false);
  const ask = useServerFn(askPerry);
  const inputRef = useRef(null);
  const listRef = useRef(null);

  useEffect(() => {
    if (open) inputRef.current?.focus();
  }, [open]);

  useEffect(() => {
    if (!open) return undefined;
    const onKeyDown = (event) => {
      if (event.key === "Escape") setOpen(false);
    };
    document.addEventListener("keydown", onKeyDown);
    return () => document.removeEventListener("keydown", onKeyDown);
  }, [open]);

  useEffect(() => {
    if (listRef.current) listRef.current.scrollTop = listRef.current.scrollHeight;
  }, [messages, thinking, open]);

  const send = async (text) => {
    const value = text.trim();
    if (!value || thinking) return;
    const history = messages
      .filter((message) => message.text)
      .map((message) => ({ role: message.role === "user" ? "user" : "assistant", content: message.text }))
      .slice(-10);
    setMessages((current) => [...current, { role: "user", text: value, links: [] }]);
    setDraft("");
    setThinking(true);
    try {
      const { answer } = await ask({ data: { question: value, history } });
      setMessages((current) => [
        ...current,
        {
          role: "perry",
          text: answer || "I'm not sure I have that one. Ask me about a program, transfer, cost or internships, or talk it through with CBE advising.",
          links: [],
        },
      ]);
    } catch {
      setMessages((current) => [
        ...current,
        {
          role: "perry",
          text: "I couldn't reach my notes just now. Try again in a moment, or contact CBE advising at cbeadvising@csueastbay.edu or (510) 885-3323.",
          links: [],
        },
      ]);
    } finally {
      setThinking(false);
    }
  };

  return (
    <>
      {!open && (
        <button
          type="button"
          onClick={() => setOpen(true)}
          className="fixed bottom-24 right-4 z-40 flex min-h-14 items-center gap-2.5 rounded-full border-2 border-foreground bg-primary py-1.5 pl-1.5 pr-5 text-primary-foreground shadow-[0_5px_0_hsl(var(--foreground))] transition-transform hover:-translate-y-0.5 print:hidden lg:bottom-6"
          aria-label="Ask Perry, the College of Business and Economics guide"
        >
          <span className="flex h-10 w-10 items-center justify-center overflow-hidden rounded-full bg-white/15">
            <Image src={PERRY_IMAGE} alt="" className="h-10 w-10 object-contain" fittingType="fit" />
          </span>
          <span className="text-sm font-semibold">Ask Perry</span>
        </button>
      )}

      {open && (
        <div
          role="dialog"
          aria-label="Ask Perry, the College of Business and Economics guide"
          className="fixed bottom-24 right-3 z-40 flex max-h-[calc(100vh-9rem)] w-[min(94vw,26rem)] flex-col overflow-hidden rounded-3xl border-2 border-foreground bg-card shadow-[0_8px_0_hsl(var(--foreground))] print:hidden lg:bottom-6"
        >
          <div className="flex items-start gap-3 bg-foreground px-5 py-4 text-white">
            <span className="mt-0.5 h-11 w-11 shrink-0 overflow-hidden rounded-full bg-white/10">
              <Image src={PERRY_IMAGE} alt="" className="h-11 w-11 object-contain" fittingType="fit" />
            </span>
            <div className="min-w-0 flex-1">
              <p className="font-heading text-sm font-semibold">Ask Perry</p>
              <p className="text-[11px] leading-snug text-white/60">AI guide · answers from CBE program data</p>
            </div>
            <button
              type="button"
              onClick={() => setOpen(false)}
              className="inline-flex h-9 w-9 items-center justify-center rounded-full text-white/70 hover:bg-white/10 hover:text-white"
              aria-label="Close Ask Perry"
            >
              <X className="h-4 w-4" aria-hidden="true" />
            </button>
          </div>

          <div ref={listRef} className="flex-1 space-y-3 overflow-y-auto px-4 py-4" aria-live="polite">
            {messages.map((message, index) => (
              <div key={index} className={message.role === "user" ? "flex justify-end" : "flex justify-start"}>
                <div
                  className={`max-w-[88%] rounded-2xl px-3.5 py-2.5 text-sm leading-relaxed ${
                    message.role === "user"
                      ? "rounded-br-sm bg-primary text-primary-foreground"
                      : "rounded-bl-sm bg-secondary text-foreground"
                  }`}
                >
                  <p>{message.text}</p>
                  {message.links?.length > 0 && (
                    <div className="mt-2.5 flex flex-col gap-1.5">
                      {message.links.map((link) =>
                        link.action === "advising" ? (
                          <button
                            key={link.label}
                            type="button"
                            onClick={() => {
                              setOpen(false);
                              openAdvising();
                            }}
                            className="inline-flex items-center gap-1 text-left text-xs font-semibold text-primary underline underline-offset-2"
                          >
                            {link.label}
                            <ArrowRight className="h-3 w-3" aria-hidden="true" />
                          </button>
                        ) : link.to ? (
                          <Link
                            key={link.label}
                            to={link.to}
                            onClick={() => setOpen(false)}
                            className="inline-flex items-center gap-1 text-xs font-semibold text-primary underline underline-offset-2"
                          >
                            {link.label}
                            <ArrowRight className="h-3 w-3" aria-hidden="true" />
                          </Link>
                        ) : (
                          <a
                            key={link.label}
                            href={link.href}
                            target="_blank"
                            rel="noopener noreferrer"
                            className="inline-flex items-center gap-1 text-xs font-semibold text-primary underline underline-offset-2"
                          >
                            {link.label}
                            <ArrowRight className="h-3 w-3" aria-hidden="true" />
                          </a>
                        )
                      )}
                    </div>
                  )}
                </div>
              </div>
            ))}
            {thinking && (
              <div className="flex justify-start">
                <div className="rounded-2xl rounded-bl-sm bg-secondary px-3.5 py-2.5 text-sm text-muted-foreground">
                  Perry is thinking…
                </div>
              </div>
            )}
          </div>

          <div className="border-t border-border px-4 py-3">
            <button
              type="button"
              onClick={() => {
                setOpen(false);
                openAdvising();
              }}
              className="mb-2.5 flex w-full items-center justify-center gap-1.5 rounded-full border-2 border-foreground bg-sun px-3 py-2 text-xs font-bold text-foreground transition-colors hover:bg-gold"
            >
              <CalendarDays className="h-3.5 w-3.5" aria-hidden="true" />
              Schedule with an Academic Advisor
            </button>
            <div className="mb-2 flex flex-wrap gap-1.5">
              {officeHours.map((item) => (
                <Link
                  key={item.to}
                  to={item.to}
                  onClick={() => setOpen(false)}
                  className="rounded-full border-2 border-foreground bg-sun px-2.5 py-1.5 text-[11px] font-bold text-foreground hover:bg-gold"
                >
                  {item.label}
                </Link>
              ))}
            </div>
            <div className="mb-2.5 flex flex-wrap gap-1.5">
              {quickReplies.map((reply) => (
                <button
                  key={reply}
                  type="button"
                  onClick={() => send(reply)}
                  className="rounded-full border border-border px-2.5 py-1.5 text-[11px] font-medium text-muted-foreground hover:border-primary hover:text-primary"
                >
                  {reply}
                </button>
              ))}
            </div>
            <form
              onSubmit={(event) => {
                event.preventDefault();
                send(draft);
              }}
              className="flex items-center gap-2"
            >
              <label htmlFor="perry-input" className="sr-only">
                Ask Perry a question
              </label>
              <input
                id="perry-input"
                ref={inputRef}
                value={draft}
                onChange={(event) => setDraft(event.target.value)}
                placeholder="Ask anything about CBE"
                className="h-11 w-full rounded-full border border-border bg-secondary px-4 text-sm outline-none focus:border-primary"
              />
              <button
                type="submit"
                disabled={thinking}
                className="inline-flex h-11 w-11 shrink-0 items-center justify-center rounded-full bg-primary text-primary-foreground disabled:opacity-50"
                aria-label="Send message"
              >
                <Send className="h-4 w-4" aria-hidden="true" />
              </button>
            </form>
            <p className="mt-2 flex items-center gap-1 text-[10px] leading-snug text-muted-foreground">
              <MessageCircle className="h-3 w-3" aria-hidden="true" />
              Perry answers from CBE program, transfer and cost data. Confirm official details with CBE advising.
            </p>
          </div>
        </div>
      )}
    </>
  );
}
